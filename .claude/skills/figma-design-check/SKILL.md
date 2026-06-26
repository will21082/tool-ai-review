---
name: figma-design-check
description: Check một frame hoặc luồng Figma theo checklist khách POS_UI-237 共通課題 và checklist UI/UX nội bộ. Khi user dán link Figma (frame hoặc nhóm frame) và yêu cầu review/check theo checklist, dùng Figma MCP để đọc design, tải ảnh render, đối chiếu từng mục checklist, xuất danh sách điểm chưa đạt + việc cần sửa cụ thể.
---

# Skill: Figma Design Check theo Checklist 共通課題 (POS_UI-237) + UI/UX nội bộ

## Mục đích

Khi designer làm xong một design, thay vì check thủ công, người dùng dán link Figma và yêu cầu review. Skill sẽ:

1. Đọc design qua Figma MCP (`mcp__figma__get_figma_data`, `mcp__figma__download_figma_images` hoặc figma-mcp-go tools).
2. Đối chiếu với CHECKLIST CHUẨN ở phần PHỤ LỤC cuối file này.
3. Xuất danh sách điểm KHÔNG đạt + việc cần sửa, để gửi lại designer.

QUAN TRỌNG:
- Chỉ check theo đúng các mục trong checklist phụ lục. KHÔNG tự bịa, KHÔNG thêm tiêu chí UI/UX cá nhân ngoài checklist.
- KHÔNG dùng emoji/icon trong output (theo memory feedback nội bộ).
- Mỗi điểm NG phải ghi rõ "cần sửa cái gì, sửa thành cái gì" — không chung chung.

## Khi nào dùng

- User gõ: "check frame [link figma]", "check luồng [link figma]", "review design này theo checklist".
- User dán link Figma của 1 frame hoặc 1 luồng (nhiều frame) và muốn review.
- User hỏi: "đã fix chưa", "đối chiếu feedback POS_UI-XXX với màn".

## Quy trình thực hiện

### Bước 1 — Đọc design từ Figma (METADATA FIRST)

Skill hỗ trợ 2 loại MCP server. Pick tool theo MCP đang active:

**Option A — figma-developer-mcp (Framelink, REST API)**
- Tool: `mcp__figma__get_figma_data` với `fileKey` + `nodeId`.
- Hạn chế: tốn Figma API rate limit; plan Starter/Viewer/Collaborator dễ hit 429.

**Option B — figma-mcp-go (Plugin Bridge, KHÔNG rate limit) — KHUYẾN NGHỊ**
- Yêu cầu: Figma Desktop mở + plugin `figma-mcp-go` đang chạy trong file Figma cần review.
- Tool dùng cho review (read-only):
  - `mcp__figma-mcp-go__get_design_context` — depth-limited tree với `detail` level (`minimal`/`compact`/`full`). Đây là tool chính.
  - `mcp__figma-mcp-go__get_document` — full current page tree.
  - `mcp__figma-mcp-go__get_node` / `get_nodes_info` — single/multiple node by ID.
  - `mcp__figma-mcp-go__scan_text_nodes` — TẤT CẢ text node trong subtree (cực hữu ích cho check typo Japanese, full-width/half-width, ¥/円).
  - `mcp__figma-mcp-go__search_nodes` — tìm node theo tên/type. **DÙNG TRƯỚC** cho mọi pattern check trên toàn section (xem Bước 1.7).
  - `mcp__figma-mcp-go__get_styles` — paint/text/effect/grid styles.
  - `mcp__figma-mcp-go__get_local_components` — components + variants.

Pick Option B khi có thể (free, không rate limit, đọc data live từ Figma Desktop).

Nếu file lớn (>200k chars output) → output tự lưu ra file, dùng Grep/Read theo chunk.

**CHỐNG LAG / TIMEOUT — BẮT BUỘC áp dụng khi dùng Option B:**

Plugin figma-mcp-go chạy trong Figma main thread. `get_node` đệ quy serialize toàn bộ subtree + resolve mọi component instance → block thread → Figma freeze khi node lớn. Tuân theo thứ tự sau:

1. **TUYỆT ĐỐI KHÔNG gọi `get_node` trên section hoặc group chứa nhiều màn** — freeze/timeout chắc chắn. `get_node` chỉ gọi trên **1 FRAME CON riêng lẻ**.

2. **Quy trình lấy data theo từng bước:**
   - Bước 1: `get_metadata` với node ID section/frame cha → chỉ lấy danh sách children IDs (rất nhẹ, không serialize subtree).
   - Bước 2: `get_node` từng FRAME CON một, xong 1 màn → ghi kết quả → mới sang màn tiếp. KHÔNG gọi nhiều node song song.
   - Bước 3: `scan_text_nodes` cho từng màn nếu cần check text (nhẹ hơn `get_node`, ưu tiên cho check typo/format).

3. **`get_node` KHÔNG nhận params extra** — schema chỉ có `nodeId`. KHÔNG truyền `detail`, `dedupe_components` hay bất kỳ param nào khác vào `get_node` (sẽ bị ignore, không có tác dụng).

4. **`get_design_context` mới có params giảm data** — dùng để overview cả page:
   - `detail: minimal` — bỏ fills/strokes/effects/shadow, giảm ~50% data
   - `dedupe_components: true` — instance chỉ lưu ID + override → giảm thêm 60-80%
   - `depth: 1` — giới hạn depth. KHÔNG để depth không giới hạn (max depth: 2).

5. **KHÔNG dùng `get_document`** (đọc toàn page) — tool nặng nhất, gây freeze lâu nhất.

6. **Chia nhỏ theo màn**: review từng màn con tuần tự, không gọi loạt nhiều node cùng lúc. Mỗi lần xong 1 màn → ghi kết quả → mới tiếp màn sau.

7. **`scan_text_nodes` chỉ gọi trên 1 frame đại diện** mỗi template group — KHÔNG scan tất cả states (state 1/2/3 của cùng 1 template sẽ có cùng lỗi vì share component node). Xem Bước 1.7 để biết cách dùng `search_nodes` thay thế.

**KHÔNG export screenshot blanket** với cả 2 option. Chỉ export khi rule cụ thể cần verify visual.

### Bước 1.5 — Export ảnh CHỈ KHI CẦN (optional)

Chỉ export khi gặp rule cần verify visual mà metadata không đủ:

| Tình huống | Lý do cần ảnh |
|---|---|
| Check **POS_UI-353 / B6-7** (chiều cao row) | Padding ≠ row height khi row có `sizing.vertical: fill` (tự stretch theo container) |
| Check **POS_UI-457 / B3-1** (tab 枠あり vs 枠なし) | Border chỉ thấy rõ qua visual, không match qua property đơn giản |
| Check **B6-6** (scroll thực tế) | Cần thấy scrollbar visible hoặc content overflow |
| Check **B10-1** (見切れ防止) | Cần thấy 最終行 có bị cắt thật không |
| Đánh giá visual balance / "có đẹp không" | Không quyết được qua property |
| Verify khi user phản hồi review sai | False positive cần check lại |

Cách export (theo MCP đang dùng):
- Option A: `mcp__figma__download_figma_images` với `fileKey` + `nodes` array.
- Option B: `mcp__figma-mcp-go__get_screenshot` (return base64) hoặc `mcp__figma-mcp-go__save_screenshots` (lưu disk, không tốn API call).

Nguyên tắc:
- Chỉ export 1-3 ảnh màn liên quan, KHÔNG export hàng loạt 10-20 màn 1 lúc.
- Lưu vào `figma-export/<section>/<frame_name>.png`.

**KHÔNG export ảnh "for safety" / "để chắc chắn" khi metadata đã đủ thông tin.**

### Bước 1.7 — FAST PATH: Dùng search_nodes cho toàn section (LUÔN LÀM TRƯỚC)

`search_nodes` tìm node theo **layer name** trên toàn section trong 1 call — nhanh hơn scan_text_nodes hàng chục lần. Chạy song song trước khi dive vào từng màn:

```
# Chạy tất cả các call sau SONG SONG (parallel):
search_nodes(nodeId=<section_id>, query="~",       types=["TEXT"])  → B3-4: range separator ~
search_nodes(nodeId=<section_id>, query="閉じる",   types=["TEXT"])  → POS_UI-239
search_nodes(nodeId=<section_id>, query="機能説明", types=["TEXT"])  → POS_UI-475
search_nodes(nodeId=<section_id>, query="・・・",   types=["TEXT"])  → POS_UI-476
```

**Kết quả trả về tức thì, không tạo file lớn, không cần agent parse.**

| Pattern | Tìm được qua search_nodes? | Lý do |
|---|---|---|
| `~` (U+007E) | **CÓ** — node name thường là literal `~` | Layer name = content |
| `閉じる` | **CÓ** — button text node thường có name khớp | Layer name = content |
| `機能説明` | **CÓ** | Layer name = content |
| `・・・` | **CÓ** | Layer name = content |
| `·` (U+00B7) | **KHÔNG** — node name dùng `・` (template name), characters mới là `·` | Instance override |

**Với `·` (U+00B7):** Dùng `scan_text_nodes` nhưng chỉ trên **1 frame đại diện** mỗi template group (C000001 state 1, S-screen state 1...). Các state 2, 3 cùng template sẽ share node gốc → cùng lỗi → không cần scan riêng.

**Tổng kết thời gian:**
- Cũ: scan_text_nodes × N màn → ~20-30 calls, file 60-90KB mỗi lần → agent parse
- Mới: search_nodes × 4 (parallel) + scan 1 frame đại diện → ~5-8 calls, kết quả tức thì

### Bước 1.6 — Phần lớn rule check qua metadata

| Rule | Check qua metadata bằng |
|---|---|
| POS_UI-350 (button footer 戻る/印刷/進む) | Đọc `text` của button instance trong footer |
| POS_UI-351 (No alignment) | `textAlignHorizontal` + position của cột No |
| POS_UI-352 (件数 右上) | `justifyContent: flex-end` của frame chứa 件数 |
| POS_UI-353 (row height ②選択操作 rộng) | Property `itemSpacing` + `paddingTop/Bottom` của row instance |
| POS_UI-238 (icon search/camera) | Tên component / image-svg name |
| POS_UI-239 (閉じる → 戻る) | `text` của button popup |
| POS_UI-240 (進む → 印刷 khi TRIGGER in thật) | `text` của button trên màn có button "in thật" |
| POS_UI-244 (text alignment) | `textAlignHorizontal` |
| **POS_UI-399 (font 20px 数値)** | `fontSize` của text 金額/数量/枚数/件数 (chỉ áp 本精算 hiện tại) |
| **POS_UI-403 (width fit max 文字数)** | So `characterCount` của sample data với `width` của textbox |
| **POS_UI-425 (sort indicator 1段/2段)** | Đếm tầng của row trong bảng + check visual indicator ▲▼ |
| **POS_UI-428 (￥ vs 円)** | Match ký tự `￥` (cố định) vs `円` (動的 vd 値引き) trong `text` |
| **POS_UI-429 (số format)** | Regex check `￥999,999,999` / `-999,999,999` / `999999999` |
| **POS_UI-455 (radio vs dropdown)** | Đếm option trong group, check component (Radio vs Dropdown) |
| **POS_UI-456 (popup pattern A/B/C/D)** | Đếm button trong popup + `text` của popup |
| **POS_UI-457 (tab 枠なし)** | `strokes` của tab frame — phải rỗng cho 左側の小タブ + 全画面の大タブ |
| **POS_UI-475 (xóa 機能説明)** | Search text node 「機能説明」 trong màn C000001 担当者入力 |
| **POS_UI-476 (・・・ → 9-grid icon)** | Search icon component có name `nav-icon-grid` thay vì 「・・・」 |
| B1-2 màu header | `fills` hex code của Header frame |
| B1-3 NV underline | `textDecoration: UNDERLINE` |
| B2-1 stepbar 5 step | Đếm element trong Footer/Stepbar component |
| B3-4 typo `~` vs `〜` | **Dùng `search_nodes(query="~", types=["TEXT"])` trên toàn section** — node name là literal `~`, tìm được ngay, 1 call. | 
| B3-4 typo `·` vs `・` | `scan_text_nodes` trên **1 frame đại diện** mỗi template group, match `characters` field. **TUYỆT ĐỐI KHÔNG dùng `name`** — `name` là component template name, `characters` mới là text thực hiển thị. **BỎ QUA node có `visible: false` hoặc ancestor `visible: false`** |
| B6-3 popup button | `text` + layout `justifyContent` của popup |

### Bước 2 — Đối chiếu từng mục checklist

Với mỗi frame, duyệt qua TẤT CẢ các mục trong PHỤ LỤC. Mỗi mục đánh một trong:

- `OK` — design đã đúng theo checklist.
- `NG` — design vi phạm checklist → ghi rõ việc cần sửa.
- `N/A` — mục không áp dụng cho frame này (vd frame không có bảng thì các mục về bảng là N/A).

**QUY TẮC VISIBLE:FALSE — BẮT BUỘC:**
- Node có `visible: false` hoặc có bất kỳ ancestor nào có `visible: false` → **tự động N/A** cho MỌI rule, KHÔNG flag NG.
- `scan_text_nodes` và `get_node` đều trả về text của node hidden. Trước khi flag bất kỳ text node nào là NG, kiểm tra property `visible` của chính node đó và các frame cha. Nếu bất kỳ cấp nào có `visible: false` → bỏ qua.
- Node KHÔNG có `visible: false` nhưng bị chồng hoàn toàn bởi layer khác (z-order overlap) và không hiển thị trong BẤT KỲ exported frame nào → xử lý như `visible: false` → N/A, KHÔNG flag NG. Cách xác nhận: export screenshot frame đó, nếu node không thấy trong ảnh → coi là ẩn.

### Bước 3 — Viết "việc cần sửa" cho mỗi điểm NG

- Văn phong: mệnh lệnh ngắn, rõ việc (đối tượng + hành động + giá trị mới).
- Giữ nguyên thuật ngữ tiếng Nhật gốc (戻る/印刷/進む, 再表示, No, 件数, ...).
- Cố gắng nêu node ID hoặc tên component cụ thể nếu trích được từ Figma data.

### Bước 4 — Xuất output

**LƯU FILE:**
- Bối cảnh: user review theo **luồng (flow)** — mỗi luồng gồm nhiều màn cùng nghiệp vụ.
- LUÔN lưu file MD output vào folder `output/` ở project root: `C:/Users/anh.nguyenhoang/Desktop/Tool-CheckDesign/output/`.
- Folder `output/` đã được tạo sẵn — không cần tạo lại.
- **Convention tên file: `<tên luồng>_<YYYY-MM-DD>.md`**
  - Ví dụ: `M131_本精算_2026-06-26.md`
  - Ví dụ: `M078_仕入返品予定_2026-06-26.md`
  - Ví dụ: `M138_2026-06-26.md`
  - Tên luồng = code section/module (M078, M131, M138...) + (optional) tên nghiệp vụ chính.
  - Nếu tên có ký tự khó dùng làm filename → giữ ASCII/romaji, rút gọn.
- 1 file = 1 luồng = tất cả màn trong luồng đó (mỗi màn 1 section, verdict PASS/NG riêng).

**FORMAT OUTPUT — mỗi màn 1 bảng rule × PASS/NG/N/A:**

```markdown
# REVIEW DESIGN — <tên section/màn chính>

Frame Figma: <link>
Áp dụng checklist: POS_UI-237 共通課題 + Phụ lục B
Ngày kiểm tra: <YYYY-MM-DD>

---

## Màn 1: <tên màn> (#<nodeId>)

| Rule | Verdict | Ghi chú |
|------|---------|---------|
| POS_UI-239 | N/A | Không có popup |
| POS_UI-240 | PASS | Button 「印刷」đúng — màn trigger in thật |
| POS_UI-350 | PASS | Footer: 戻る + 印刷 |
| POS_UI-351 | N/A | Không có bảng |
| POS_UI-352 | N/A | Không có bảng |
| POS_UI-425 | N/A | Không có bảng |
| POS_UI-428 | 要確認 | Ký tự `¥` trong 金額 — cần verify U+00A5 vs U+FFE5 |
| POS_UI-455 | N/A | Không có select control |
| POS_UI-456 | N/A | Không có popup |
| POS_UI-457 | PASS | Tab 「明細情報」「商品情報」không có strokes (枠なし) |
| POS_UI-475 | N/A | Không phải C000001 |
| POS_UI-476 | PASS | Không có icon ・・・ |
| B1-2 | PASS | Header màu #00838C (teal) |
| B3-4 | NG | `·` (U+00B7) → `・` (U+30FB) trong "レジ担当者·発行担当者..." |

**Verdict: NG** — B3-4: Đổi `·` → `・` trong sub-header text.

---

## Màn 2: <tên màn> (#<nodeId>)

| Rule | Verdict | Ghi chú |
|------|---------|---------|
| ... | ... | ... |

**Verdict: PASS**

---

# TỔNG HỢP

| # | Màn | Node ID | Verdict |
|---|-----|---------|---------|
| 1 | C000001 × 6 | 3318:3226… | NG |
| 2 | S078001 | 3318:3410 | NG |

P1 — Sửa ngay:
- ...

P2 — Cần confirm visual/SMJ:
- ...
```

**Quy tắc viết bảng:**
- Chỉ liệt kê rule THỰC SỰ áp dụng cho màn đó — màn không có popup thì bỏ hàng POS_UI-456/239.
- **PASS** = đã đúng theo checklist, ghi ngắn gọn lý do vào Ghi chú.
- **NG** = vi phạm, ghi rõ hiện trạng → cần đổi thành gì trong Ghi chú.
- **N/A** = rule không áp dụng cho màn này, ghi lý do.
- **要確認** = không đủ data để kết luận, ghi cần verify cái gì.
- **Verdict tổng** = NG nếu có BẤT KỲ rule nào NG; PASS nếu không có rule nào NG (chỉ có PASS/N/A/要確認).

---

## PHỤ LỤC A — CHECKLIST CHUẨN [POS_UI-237] 共通課題

Nội dung phần A là phần chốt của khách hàng SMJ (tiếng Nhật). KHÔNG sửa nghĩa, KHÔNG bỏ mục. Khi KH ban hành rule 共通課題 mới — thêm vào đây.

### POS_UI-350 — 現行アプリの機能ボタン配置方針

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Component Behavior — Button | Áp dụng cho TẤT CẢ màn: footer部 và vùng dưới bảng KHÔNG đặt nút chức năng — chỉ giữ duy nhất 「戻る」「印刷」「進む」. Nếu trường hợp đặc biệt cần đặt thêm nút khác → bắt buộc confirm với SMJ kèm lý do |
| 2 | Component Behavior — Button | Áp dụng cho TẤT CẢ màn: nút 「再表示」 (và các nút update系 tương tự) → thay bằng update icon (refresh icon) đặt trên bảng, không đặt nút text ở footer |
| 3 | Component Behavior — Button | Áp dụng cho TẤT CẢ màn: nút 「時間順」「任意順」 và các cặp 表示順切替 tương tự → đổi thành **radio button** (KH 訂正 2026-06-17, không còn dùng toggle switch như chốt ban đầu) |

### POS_UI-351 — No項目の配置方針

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Data Format — Text Alignment | Áp dụng cho TẤT CẢ bảng: cột 「No」 dùng căn phải (右揃え) — không căn trái, không căn giữa |
| 2 | Layout & Size — Field | Đối với bảng dạng 1 段 (1 dòng/record): cột 「No」 đặt căn phải của cell (右に配置) |
| 3 | Layout & Size — Field | Đối với bảng dạng 2 段 trở lên (multi-line/record): cột 「No」 đặt ở top-right của cell (右上に配置) |

### POS_UI-352 — 表の件数表示位置

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Layout & Size — Field | Áp dụng cho TẤT CẢ bảng (table thực sự, KHÔNG áp dụng cho card list): đặt label hiển thị 件数 (vd 「7件」) ở vị trí 右上 của bảng — không đặt 右下 hay vùng khác |
| 2 | Layout & Size — Field | Đối với bảng dạng タブ切替: 件数 vẫn đặt 右上, mỗi tab giữ vị trí 右上 nhất quán |

### POS_UI-353 — 一覧画面における行高さと表示行数の仕様について

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Layout & Size — Field | Phân loại 一覧画面 thành 2 nhóm: ①参照のみ → ưu tiên 現行の表示行数, 行高 hẹp; ②選択操作 → ưu tiên 操作性, 行高 rộng |
| 2 | Component Behavior — List data | Màn 選択操作: chấp nhận số dòng/page giảm so với 現行アプリ (do 行高 tăng) — 顧客合意済み 方針 "ưu tiên thao tác không nhầm" > "1 lúc thấy nhiều thông tin" |
| 3 | Component Behavior — List data | Nếu giảm số dòng/page gây UX issue → bổ sung UI compensate: cải thiện scroll, 検索・絞込 — không chỉ đổi 行高 |

### POS_UI-399 — 金額・数量などはフォントサイズを20pxに統一

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Visual Style — Field | Font-size **20px** đồng nhất cho TẤT CẢ **数値表示フィールド**: 金額 (単価, 合計, 税込), 数量, 枚数, 件数, テーブル/カード内 các 数値項目. Hiện tại pilot ở 本精算; KH 伊藤 push 06-23 mở rộng toàn Phase 1, chờ confirm scope cuối |
| 2 | Visual Style — Field | KHÔNG tự nhân rộng 20px sang **タイトル** / **label text**. Title font case-by-case theo KH chỉ định riêng từng màn (vd POS_UI-230, 432, 308) — mặc định giữ 16px |

### POS_UI-403 — テキストボックス・ラベル・リスト幅の設計原則

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Layout & Size — Field | Width của TẤT CẢ control (textbox/label/list) phải đủ chứa **max 文字数** theo spec hiện hành. KHÔNG được set width rộng quá max (tránh dư padding/余白) |
| 2 | Layout & Size — Field | Tra max 桁数 + 半角/全角 từ プログラム仕様書 sheet 「画面項目説明－XX」 — đường dẫn SVN: `https://54.64.199.139/svn/KsTabletPOS/9000_参考資料/【現行】プログラム仕様書`. KHÔNG suy đoán giá trị max |

### POS_UI-425 — 表のソートインジゲータについて

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Visual Style — Field | Bảng **1段表** (1 dòng/record) → **HIỂN THỊ** sort indicator (▲▼) ở header cột có sort |
| 2 | Visual Style — Field | Bảng **2段表 trở lên** → **KHÔNG hiển thị** sort indicator (cả 1段目 lẫn 2段目). Nếu user requirement cần sort → bổ sung chức năng sort RIÊNG (button/UI khác) |
| 3 | Visual Style — Field | Refine theo POS_UI-282 c-763677826: trên cùng 1 bảng, sort indicator theo **focus state** — focus trên header field bên ngoài bảng (vd 種別付与先/絞込み/手入力) → ẩn; focus trên 一覧 → hiện |

### POS_UI-428 — 金額表記「￥」「円」の使い分け

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Data Format — Số tiền | Áp dụng ký hiệu **「￥」** cho **静的データ** (giá trị cố định / 状態 会計上 確定値): 商品単価, 小計, 合計, 税額, 預かり金 — trên TOÀN 画面 |
| 2 | Data Format — Số tiền | Áp dụng ký hiệu **「円」** cho **動的アクション** (biến động / operation): ○○円割引, ○○円還元 — 値引き, ポイント付与, キャンペーン liên quan 変動・操作 |
| 3 | Data Format — Số tiền | KHÔNG mix 「￥」 và 「円」 cùng 1 màn cho cùng loại dữ liệu |

### POS_UI-429 — 数値表記における符号と通貨記号ルール

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Data Format — Số tiền | **金額 dương**: `￥999,999,999` (có 「￥」 + dấu phẩy phân tách) |
| 2 | Data Format — Số tiền | **金額 âm**: `-999,999,999` (CÓ minus, **KHÔNG「￥」**, có dấu phẩy) |
| 3 | Data Format — Số tiền | **数量 dương**: `999999999` (KHÔNG「￥」, KHÔNG dấu phẩy) |
| 4 | Data Format — Số tiền | **数量 âm**: `-999999999` (CÓ minus, KHÔNG「￥」, KHÔNG dấu phẩy) |

### POS_UI-455 — 選択式UIについて

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Component Behavior — Field | Số lựa chọn **2~3** → dùng **ラジオボタン (radio button)** |
| 2 | Component Behavior — Field | Số lựa chọn **4 trở lên** → dùng **ドロップダウンリスト (dropdown list)** |
| 3 | Component Behavior — Field | Trường hợp đặc thù (space hẹp / visual không đẹp) → KHÔNG tự ý dùng UI khác, phải **協議 với SMJ** trước khi quyết |
| 4 | Component Behavior — Field | Khi radio buộc phải có default empty: bổ sung option **「指定なし」** vào group radio làm default selected (xem POS_UI-236) |

### POS_UI-456 — メッセージレイアウトについて

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Layout & Size — Popup | **パターンA** (1 button): nút 【ボタンA】 căn **GIỮA** dưới text |
| 2 | Layout & Size — Popup | **パターンB** (2 button): **【ボタンA】 [space] 【ボタンB】** — đặt **trái-phải** theo style **M013 Web通販指示未処理照会** hiện hành (KH 河野 訂正 06-22: không center-equal-spacing) |
| 3 | Layout & Size — Popup | **パターンC** (3 button): **【ボタンA】【ボタンB】【ボタンC】** căn đều khoảng cách (equal spacing) dưới text |
| 4 | Layout & Size — Popup | **パターンD** (0 button — message-only): popup「印刷中」「処理中」/各 loading message — KHÔNG có button, message text **中央寄せ** (theo 現行 POS pattern). KH bổ sung 06-22 |
| 5 | Layout & Size — Popup | Khi gặp pattern mới ngoài A/B/C/D → confirm SMJ trước khi áp dụng |
| 6 | Layout & Size — Popup | Message text alignment: theo 現行 POS từng màn (vd「印刷中」 popup → center; popup khác có thể left) |

### POS_UI-457 — タブのデザイン方針について

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Visual Style — Tab | **右側の小タブ** → giữ nguyên design hiện tại |
| 2 | Visual Style — Tab | **左側の小タブ** → dùng **「枠なし」** (KHÔNG viền/border), spread rộng ra trái |
| 3 | Visual Style — Tab | **全画面の大タブ** → dùng **「枠なし」** (KHÔNG viền), spread left-right |
| 4 | Visual Style — Tab | Lý do: 「枠なし」 đẹp hơn + giữ được visibility nội dung bên trong. 「枠あり」 padding tăng → vùng hiển thị hẹp lại (KHÔNG dùng) |

Ảnh hưởng: 売上 (M005), Web通販指示未処理照会, 配送状況照会 (M047). KH chốt 2026-06-24.

### POS_UI-475 — 配送業務端末メニューの「機能説明」削除

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Component Behavior — Field | TẤT CẢ màn **C000001 担当者入力** trên toàn メニュー → **KHÔNG hiển thị** label「機能説明」. KH chốt 2026-06-22 |

### POS_UI-476 — 「・・・」アイコンの代替案

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Visual Style — Button | Thay thế **TẤT CẢ icon「・・・」** (3-dot ellipsis) trên toàn 画面 bằng **■ 9-point grid icon** (file `fontisto_nav-icon-grid.svg`). Áp dụng cả design mới sau này. KH chốt 2026-06-23 |

### POS_UI-238 — 虫眼鏡アイコンとカメラアイコン

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Visual Style — Tab | Xóa icon kính lúp trên toàn bộ màn hình |
| 2 | Visual Style — Tab | Xóa chữ 「スキャン」 trên icon máy ảnh; thay icon kính lúp bằng icon máy ảnh trên các màn cần chức năng camera |

### POS_UI-239 — 「閉じる」ボタン → 「戻る」ボタン

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Component Behavior — Popup | Đổi tên nút 「閉じる」 thành 「戻る」 trên TẤT CẢ popup. **GLOBAL REPLACE** — KHÔNG dùng「閉じる」 ở bất kỳ chỗ nào |

### POS_UI-240 — 印刷画面遷移は「印刷」ボタン

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Component Behavior — Table | Đổi tên nút 「進む」 thành 「印刷」 CHỈ trên button mà click sẽ TRIGGER hành động in thật (chuyển sang 処理中 / printing process). KHÔNG áp dụng cho button đi sang màn trung gian (vd 印刷担当者入力, màn chọn phân loại) — các button này giữ 「進む」. Hỏi: "click button này → màn kế tiếp có chạy in luôn không?" Nếu có → 「印刷」. Nếu chỉ chuyển sang màn input/preview tiếp theo → 「進む」 |

### POS_UI-241 — 窮屈なボタン

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Layout & Size — Popup | Nới rộng khoảng cách giữa các nút trong popup (hiện đang chật, dễ bấm nhầm) |

### POS_UI-244 — 文字列の揃え位置統一

| # | Category | Tiêu chí |
|---|---|---|
| 1 | Layout & Size — Field | Áp dụng nguyên tắc 揃え位置 thống nhất: No=右, コード=中央 (cố định 桁数), 数量・金額=右, 文字列=左 |

---

## PHỤ LỤC B — CHECKLIST UI/UX NỘI BỘ (Generic)

Đây là rule design tổng quát do team áp dụng cho toàn project SHARP-POS-UI-UX. KHÔNG được suy diễn cá nhân — chỉ check theo các mục dưới đây.

### B1. Header

| # | Category | Tiêu chí |
|---|---|---|
| B1-1 | Header — Tên màn hình | Tên màn, tên menu và label vùng header phải thống nhất với flow/transition diagram/current app và nhóm màn tương ứng; không dùng tên tạm hoặc tên module sai |
| B1-2 | Header — Màu | Màn thông thường: màu `#00838C` (xanh teal). Màn hủy: màu `#D43E3E` (đỏ) |
| B1-3 | Header — Thông tin nhân viên/hội viên | Tên, mã NV/hội viên để màu `#00838C` (xanh), dạng textlink (có gạch chân) |
| B1-4 | Header — Nội dung nghiệp vụ | Header thể hiện đúng thông tin theo nghiệp vụ của màn; với NV/hội viên cần check pattern chưa nhập và đã nhập |
| B1-5 | Header — 機能説明 | Trên màn **C000001 担当者入力**: KHÔNG hiển thị label「機能説明」 (đồng bộ POS_UI-475) |

### B2. Footer

| # | Category | Tiêu chí |
|---|---|---|
| B2-1 | Footer — Stepbar | Nút back luôn ở trái, các button chức năng sắp xếp từ phải qua trái. Stepbar hiển thị đủ tối đa 5 step; label khớp tên màn/flow; bỏ progress bar ở màn không cần; dùng chung nội dung với nhóm màn liên quan |
| B2-2 | Footer — Format | Header và footer các màn cùng nhóm chức năng phải đồng nhất về bố cục, màu, label, button và trạng thái |
| B2-3 | Footer — Line Button | Footer chỉ được để 「戻る」「印刷」「進む」. Button khác phải kèm lý do confirm với khách (đồng bộ với POS_UI-350) |

### B3. Visual Style

| # | Category | Tiêu chí |
|---|---|---|
| B3-1 | Tab | **右側の小タブ**: giữ nguyên hiện tại. **左側の小タブ**: dùng「枠なし」(KHÔNG viền). **全画面の大タブ**: dùng「枠なし」(KHÔNG viền). Pattern Windows bo tròn (đồng bộ POS_UI-457) |
| B3-2 | Icon search/camera | Xóa icon kính lúp toàn màn; chỉ dùng icon camera trên màn scan/camera, không hiển thị text スキャン trên icon camera (đồng bộ POS_UI-238) |
| B3-3 | Focus/inactive state | Element không focus phải dùng màu/trạng thái inactive phù hợp; icon trong dòng không focus không hiển thị như active/focused |
| B3-4 | Full-width/half-width/typo | Kiểm tra chữ số, chữ cái, 半角/全角 và typo tiếng Nhật theo rule từng màn; sample data đúng format khách yêu cầu. Đặc biệt check: `·` (U+00B7) phải là `・` (U+30FB), `~` (ASCII) phải là `〜` hoặc `～`, `Ｎｏ` (full-width) phải là `No` (half-width), dấu chấm `。` không bị nhân đôi |
| B3-5 | Sort indicator | Chỉ hiển thị sort indicator ở cột có sort; bỏ ở cột No hoặc cột không sort như 値引. Bảng 1段表: hiển thị Sort indicator. Bảng 2段表: KHÔNG hiển thị Sort indicator. Theo focus state: bảng có header bên ngoài, focus header → ẩn indicator; focus 一覧 → hiện (đồng bộ POS_UI-425) |
| B3-6 | Icon ellipsis | TẤT CẢ icon「・・・」cũ → thay bằng ■ 9-point grid icon (`fontisto_nav-icon-grid.svg`) (đồng bộ POS_UI-476) |
| B3-7 | Font 20px 数値 | 金額・数量・枚数・件数 trong 数値表示フィールド = **20px** (đang pilot 本精算, scope mở rộng theo KH chỉ định) (đồng bộ POS_UI-399) |
| B3-8 | Title font case-by-case | タイトル / label text: KHÔNG default 20px global — chỉ áp khi KH chỉ định riêng từng màn. Mặc định giữ 16px |

### B4. Component Behavior

| # | Category | Tiêu chí |
|---|---|---|
| B4-1 | List data | Hiển thị số lượng kết quả data search/data nhập ở phía trên list |
| B4-2 | Empty/focus/input states | Design phải cover đầy đủ state: chưa có data, đang focus, nhập một phần, nhập đủ, sau khi nhập 1 dòng và chờ input tiếp theo |
| B4-3 | Branch variants | Các nhánh nghiệp vụ phải có design riêng nếu label/field thay đổi (vd 販売方法: 持帰/来店/配送/宅配 và cash/non-cash payment). **Cover đủ 4 variant**, không chỉ 3 |
| B4-4 | Flow coverage | Design phải thể hiện đủ flow chuyển màn/subform: trigger, màn đến, kết quả chọn, quay lại màn gốc, state sau khi cập nhật |
| B4-5 | Tenkey/numeric input | Khi focus textbox nhập 数値/JAN/quantity/amount/member code phải hiển thị tenkey đúng loại; màn không nhập tiền không dùng nút 残り全額 |
| B4-6 | Toggle display/hide | Nếu có vùng thông tin ẩn/hiện, thiết kế cả nút 表示/非表示 và state sau khi toggle |
| B4-7 | Detail add/update logic | Khi thêm item/detail qua campaign/discount, design phải thể hiện đúng dòng được thêm/cập nhật (vd thêm dòng cuối thay vì dòng 1) |
| B4-8 | Confirm/update highlight | Màn xác nhận update data phải highlight phần thay đổi, data hiển thị khớp màn trước/sau, không dùng sample lệch |
| B4-9 | Table row actions | Action delete/edit/sort chỉ hiển thị khi focus dòng tương ứng nếu feedback/current design quy định vậy |
| B4-10 | Sample data uniqueness | Sample data trong list/table/detail không trùng nhau nếu cần minh họa nhiều dòng; dùng data khác nhau để kiểm tra layout |
| B4-11 | Multiple choice UI | **2-3 lựa chọn → radio button** (có thể bổ sung option 「指定なし」 làm default). **4+ lựa chọn → dropdown list**. Trường hợp đặc thù (space hẹp/visual không đẹp) → KHÔNG tự ý dùng UI khác, phải 協議 với SMJ trước (đồng bộ POS_UI-455) |
| B4-12 | State 入力中 + サブフォーム | Field có **subform search** (応援端末/協力店/店舗 v.v.) → thiết kế cả state **入力中** (focus + subform検索 hiển thị overlay), không chỉ default state |
| B4-13 | Tooltip 4 case | Khi text vượt cell width: design phải thể hiện **4 dòng mẫu khác nhau** — No.1 = KHÔNG「...」 / No.2 = max ký tự fit / No.3 = ký tự dư + 「...」 / No.4+ = KHÔNG「...」. Mỗi dòng data KHÁC nhau. Dùng `…` (U+2026), KHÔNG dùng `...` (ASCII 3-dot) |
| B4-14 | Sort 時間順/任意順 | Nút 「時間順」「任意順」 và các cặp 表示順切替 → **radio button** (đồng bộ POS_UI-350-3 sau correction 06-17) |
| B4-15 | 集約 popup | Khi footer cần > 3 button → gom các function vào **集約 popup** (single trigger button → popup chọn function). KHÔNG dồn footer button |

### B5. Data Format

| # | Category | Tiêu chí |
|---|---|---|
| B5-1 | Số tiền âm | Hiển thị dạng `-20,000` hoặc `-9,218`; không dùng dạng `-￥` hoặc format tiền sai vị trí dấu âm |
| B5-2 | Text Alignment | Header bảng: tất cả center. Cột No: bảng 1段 căn phải, bảng 2段+ căn phải-trên. Text/character: căn trái. Code có 桁数 cố định (JAN, ngày, mã, phân loại): căn giữa. Số lượng/tiền/số bản ghi: căn phải |
| B5-3 | Max digit/Max length | Width của TẤT CẢ control (textbox/label/list) và sample data phải đủ chứa max digit/max length nghiệp vụ (vd 会員番号 半角13桁, 氏名 全角20文字, 枠数 max 3桁). KHÔNG set width rộng quá max 文字数. Tra max từ プログラム仕様書 SVN sheet 「画面項目説明－XX」 (đồng bộ POS_UI-403) |
| B5-4 | Số tiền/Số lượng format | 金額 dương: `￥999,999,999`. 金額 âm: `-999,999,999` (KHÔNG ￥). 数量 dương: `999999999`. 数量 âm: `-999999999` (đồng bộ POS_UI-429) |
| B5-5 | Ký hiệu「￥」 | Áp dụng cho dữ liệu tĩnh (静的データ): 商品単価, 小計, 合計, 税額, 預かり金 — các 確定値/状態 会計上 (đồng bộ POS_UI-428) |
| B5-6 | Ký hiệu「円」 | Áp dụng cho dữ liệu động (動的アクション): ○○円割引, ○○円還元 — 値引き, ポイント付与, キャンペーン liên quan 変動・操作 (đồng bộ POS_UI-428) |
| B5-7 | Font 20px 数値 | 数値表示フィールド (金額/数量/枚数/件数) → font 20px (đồng bộ POS_UI-399). Đang pilot 本精算, chờ KH chốt scope toàn Phase 1 |

### B6. Layout & Size

| # | Category | Tiêu chí |
|---|---|---|
| B6-1 | Field | Label, textbox, field value và button phải căn chỉnh đều; không lệch, không để field quá dài/ngắn so với dữ liệu |
| B6-2 | Popup size | Popup đủ lớn, tận dụng không gian màn khi cần thao tác; không để ngoài popup thừa nhiều hoặc chia màn nếu 1 màn là đủ |
| B6-3 | Popup button pattern | Button đóng popup = 「戻る」 (góc trái dưới), KHÔNG dùng X. Theo POS_UI-456: **パターンA** (1 btn) center; **パターンB** (2 btn) **trái-phải kiểu M013** (KHÔNG center-equal); **パターンC** (3 btn) ngang equal spacing; **パターンD** (0 btn — message-only như 印刷中) → message **中央寄せ** (đồng bộ POS_UI-456) |
| B6-4 | Popup overlay | Lớp grey-out phía sau phủ toàn màn bao gồm header nếu các popup khác dùng pattern đó |
| B6-5 | Tránh overlap/bị che | Không để tab, scrollbar, header, popup hoặc vùng khác che nội dung; vùng thao tác phải có khoảng trống và gutter rõ ràng |
| B6-6 | Scrollbar | Thêm scrollbar khi nội dung vượt màn; scrollbar không đè lên detail/table; tương thích số dòng hiển thị yêu cầu |
| B6-7 | Số dòng list/table | Khi có yêu cầu chuẩn, hiển thị đúng số dòng + điều chỉnh chiều cao row. Với màn có thao tác selected row, ưu tiên chiều cao dòng hơn số lượng (đồng bộ POS_UI-353) |
| B6-8 | Button width/spacing | Button width phù hợp độ dài label, thống nhất trong cùng cụm; popup có khoảng cách đủ rộng tránh bấm nhầm (đồng bộ POS_UI-241) |

### B7. Layout Button

| # | Category | Tiêu chí |
|---|---|---|
| B7-1 | Nút TRIGGER hành động in | CHỈ button mà click → chạy in thật (chuyển sang 処理中 / printing process) dùng label「印刷」. Button trên màn input/preview trung gian (vd 担当者入力 → 印刷画面 chọn phân loại) giữ「進む」 vì chưa in. Test: "màn kế tiếp có chạy in không?" — có → 「印刷」, không → 「進む」 (đồng bộ POS_UI-240) |
| B7-2 | Nút 再表示 | Thay 「再表示」 và các nút update系 bằng refresh icon đặt trên bảng (đồng bộ POS_UI-350-2) |
| B7-3 | Nút 時間順/任意順 | Thay cặp 「時間順」「任意順」 và các nút 表示順切替 bằng **radio button** (đồng bộ POS_UI-350-3 sau correction 06-17) |
| B7-4 | Nút 「閉じる」 → 「戻る」 | GLOBAL REPLACE: TẤT CẢ button「閉じる」 → 「戻る」 (đồng bộ POS_UI-239) |
| B7-5 | Icon ellipsis | TẤT CẢ icon「・・・」 → thay bằng ■ 9-point grid icon (đồng bộ POS_UI-476) |

### B8. Layout Table

| # | Category | Tiêu chí |
|---|---|---|
| B8-1 | 件数 vị trí | Label số dòng「○件」đặt phải-trên của bảng (右上) (đồng bộ POS_UI-352) |
| B8-2 | 件数 với tab | Bảng có tab: 件数 giữ phải-trên ở mọi tab (đồng bộ) |
| B8-3 | No cell 1段 | Bảng 1段 (1 dòng/record): số「No」đặt phải của cell (右) (đồng bộ POS_UI-351) |
| B8-4 | No cell 2段+ | Bảng 2段 trở lên (multi-line/record): số「No」đặt phải-trên của cell (右上) (đồng bộ POS_UI-351) |
| B8-5 | Selected row | Bảng có thể tab/chọn row phải có trạng thái 1 record đang được selected |

### B9. Keyboard

| # | Category | Tiêu chí |
|---|---|---|
| B9-1 | Màn nhập 数量/金額 | Có chèn ảnh state hiển thị キーボード hoặc テンキー |

### B10. Common Patterns (lặp nhiều ticket — KH yêu cầu toàn 画面)

| # | Category | Tiêu chí |
|---|---|---|
| B10-1 | 見切れ防止 (table 最終行) | Table/list **最終行** KHÔNG được bị cắt (見切れ). Đường dọc cuối bảng không lệch. Apply baseline từ **CS00001 ガスボンベ管理番号選択** (đã được KH approve). Lặp 8+ ticket (POS_UI-254, 255, 264, 272, 275, 281, 283, ...) |
| B10-2 | Popup không che field | Popup KHÔNG che 水色 box / item quan trọng. Field input KHÔNG bị soft-keyboard che (test tablet) |
| B10-3 | Sample data 3 case | Sample table có tooltip cần ít nhất 3 dòng mẫu: ① data **tràn không fit**, ② data **fit chính xác**, ③ data **dư khoảng cách**. Lặp nhiều ticket (POS_UI-432, 309, 259, 263, 382, 386). KH cần thấy 3 case visual trong design |
| B10-4 | Cross-flow consistency | Các màn liên tiếp trong cùng flow phải có **cùng visual language** ở vị trí giống nhau (vd panel 左下 ở 3 màn liên tiếp phải đồng bộ design). Designer tư duy flow-level chứ không chỉ screen-level (POS_UI-221 c-762018704) |
| B10-5 | Cross-screen icon button cho 検索系 | Các button mở subform search (協力店検索, 法人検索, 店舗検索, ...) → dùng **icon button** thay vì text button (đồng bộ pattern các màn khác). Lặp nhiều ticket (POS_UI-417, 421, 382) |
| B10-6 | Đồng bộ với màn template | Khi KH cite "**同じ design như POS_UI-XXX**" → đọc màn template trước rồi áp pattern. KH dùng cross-reference nhiều để giảm comment (POS_UI-394/395→283, POS_UI-384→281, POS_UI-385→277) |
| B10-7 | Date sample format | 配送予定日 / 戻り予定日 / 受領日時 → dùng **`2026/12/31(木)`** half-width format chuẩn (KH yêu cầu nhiều ticket POS_UI-382, 383, 386) |

---

## CONVENTION NỘI BỘ (Memory)

Các quy ước đã thống nhất với team, áp dụng khi review:

1. **件数 chỉ cho table thực sự**: rule POS_UI-352 và B8-1 chỉ áp dụng cho table có column header + data row dạng grid. KHÔNG áp dụng cho card list (List Card_xxx). Nếu component là card stack → đánh `N/A` cho mục 件数.

2. **Padding ≠ Row height**: khi review chiều cao row/cell trong Figma, KHÔNG kết luận "row hẹp" chỉ từ padding nhỏ. Row có `sizing.vertical: fill` sẽ tự stretch theo container. Phải tải ảnh render thật về xem trước khi report. POS device touch target ~44-48px là đủ.

3. **Output không icon**: file markdown report KHÔNG dùng emoji/icon (🔴🟡🟢⚪ etc). Dùng text rõ ràng: `NG` / `OK` / `N/A` / `CẦN SỬA`. Mỗi màn phải có mục "Việc cần sửa" cụ thể, không chung chung.

4. **Map ticket với màn — fuzzy match**: tên màn trong Backlog ticket có thể KHÁC tên trong Figma (mã section S/C khác nhau, hậu tố thay đổi). Khi không match tuyệt đối → fuzzy match theo:
   - **Screen code prefix** (S131xxx, C000xxx, M138xxx) — số code thường ổn định
   - **Nội dung nghiệp vụ chính** (担当者入力, 件数入力, 印刷画面, ...)
   - **Flow context** (màn trước/sau)
   KHÔNG tự đoán khi không chắc — hỏi user.

5. **Metadata first, ảnh chỉ khi cần**: mặc định chỉ đọc metadata qua MCP. Đa số rule (~85%) check được qua property. Chỉ tải ảnh CỤ THỂ MÀN khi gặp rule visual không quyết được qua metadata (row height có `vertical: fill`, scroll thực tế, visual balance, tab 枠あり/枠なし border). KHÔNG tải ảnh hàng loạt — Figma API rate limit thấp, đã từng hit 429.

6. **Verdict PASS/NG**: mỗi màn 1 verdict ngay sau tên. PASS thì chỉ ghi "Verdict: PASS" + (optional) 1 dòng note. NG thì có "Nội dung cần sửa" liệt kê từng việc với reference rule trong `[ ]`. KHÔNG có section "TỔNG QUAN số PASS/NG", "DANH SÁCH MÀN KHÔNG CẦN SỬA", "Đã đạt" trong màn NG.

7. **Output format**: file MD lưu vào `C:/Users/anh.nguyenhoang/Desktop/Tool-CheckDesign/output/` với tên `<tên luồng>_<YYYY-MM-DD>.md` (vd `M131_本精算_2026-06-26.md`, `M138_2026-06-26.md`). 1 file = 1 luồng = tất cả màn cùng nghiệp vụ.

8. **Case-by-case không tự nhân rộng**: khi gặp rule case-by-case (font 18px cho 日時 POS_UI-308, font 20px title POS_UI-230/432, background ピンク+赤文字 cho アンマッチ state) → CHỈ áp màn KH chỉ định, KHÔNG mở rộng sang các màn khác.

9. **Pilot scope rule**: với rule pilot (vd POS_UI-399 đang scope 本精算; POS_UI-353 行高 phân nhóm) → check pilot scope trước, nếu màn ngoài scope → đánh `N/A` + ghi "không thuộc pilot, chờ KH mở rộng".

---

## OUTPUT TEMPLATE (đầy đủ)

File MD lưu tại `output/<tên luồng>_<YYYY-MM-DD>.md` (1 file = 1 luồng). Không emoji.

```markdown
# REVIEW DESIGN — <tên section/màn chính>

Frame Figma: <link>
Áp dụng checklist: <POS_UI-XXX và/hoặc Phụ lục B>
Ngày kiểm tra: <YYYY-MM-DD>
Phương pháp: Figma MCP metadata; tải ảnh CHỈ khi rule visual cần verify

---

## Màn 1: <tên màn> (#<nodeId>)

**Verdict: PASS**

(Optional: 1 dòng note nếu cần highlight gì đó.)

---

## Màn 2: <tên màn> (#<nodeId>)

**Verdict: NG**

Nội dung cần sửa:
1. **[POS_UI-XXX-Y]** hoặc **[B-X]** — Đối tượng cụ thể + hiện trạng + cần đổi thành.
2. ...

---

## Màn 3: <tên màn> (#<nodeId>)

**Verdict: NG**

Nội dung cần sửa:
1. ...

---

# TỔNG HỢP CẦN LÀM

P1 (sửa ngay):
- Màn X: <việc>

P2 (cần SMJ confirm):
- Màn Y: <việc + câu hỏi>

P3 (document/note):
- ...

---

# REFERENCE

- Figma: <link>
- Ảnh render: figma-export/<section>/*.png
```

---

## LƯU Ý KHI INVOKE

- Skill này CHỈ check design, KHÔNG sửa Figma. Figma MCP hiện tại là read-only.
- Khi user yêu cầu "sửa Figma" → giải thích tool không sửa được, đề xuất xuất report để designer tự sửa.
- Khi không tìm thấy màn trong section: hỏi user vị trí frame/node-id, KHÔNG tự đoán.
- Khi user phản hồi "không đúng / tap bình thường mà" → tải lại ảnh, verify trực quan trước khi tranh cãi.
- Khi KH ban hành 共通課題 mới trên Backlog (POS_UI-237 children) → cập nhật vào Phụ lục A. Định kỳ rà soát.
