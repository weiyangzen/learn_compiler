# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c/chunk-58077e24b5d2-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c/chunk-58077e24b5d2-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c/chunk-58077e24b5d2-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c/chunk-58077e24b5d2-00004-of-00005_research.md` |
| 5 | 1048576-1106662 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c/chunk-58077e24b5d2-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-58077e24b5d2-00001-of-00005`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`

This chunk is a generated-style Realtek RTL8822C PHY/RF configuration table source for the Linux `rtw88` wireless driver. It contains static register programming data, not executable logic beyond table declarations.

Purpose:
- Provides RTL8822C hardware initialization/calibration tables for MAC, AGC, baseband, power-gain, and RF path A.
- The data is consumed through declaration macros such as `RTW_DECL_TABLE_PHY_COND(...)` and `RTW_DECL_TABLE_BB_PG(...)`.

Important symbols/configuration:
- `rtw8822c_mac`: empty `u32` table, still exported through `RTW_DECL_TABLE_PHY_COND(rtw8822c_mac, rtw_phy_cfg_mac)`.
- `rtw8822c_agc`: large AGC gain table, mostly repeated writes to register `0x1D90`, with encoded entries covering ranges like `0x3000..0x31BF`; also adjusts `0x1D70`.
- `rtw8822c_bb`: baseband init table covering many register ranges, including `0x800..0x1EF8`, `0x3A00..0x3AA4`, and mirrored-looking `0x4000..0x41FC` blocks.
- `rtw8822c_bb_pg_type0`: structured `struct rtw_phy_pg_cfg_pair` power-gain table with band/path/rate-like selector fields, register addresses such as `0x0c20..0x0e4c`, full masks, and packed gain values.
- `rtw8822c_rf_a`: RF path A table begins here; this chunk shows register/value programming for RF registers such as `0x000`, `0x018`, `0x033`, `0x03E`, `0x03F`, `0x081`, `0x085`, `0x08A`, `0x08B`, `0x08E`, `0x0EE`, and `0x0EF`. The array is truncated before completion.

Dependencies:
- Includes `main.h`, `phy.h`, `rtw8822c.h`, and `rtw8822c_table.h`.
- Relies on table declaration macros and config callbacks/types visible by name only: `RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_BB_PG`, `rtw_phy_cfg_mac`, `rtw_phy_cfg_agc`, `rtw_phy_cfg_bb`, and `struct rtw_phy_pg_cfg_pair`.

Integration role:
- Acts as firmware-adjacent static data compiled into the driver, likely selected by RTL8822C chip support code through symbols emitted by the macros.
- Conditional marker words such as `0x83000000`, `0x90000015`, `0x93000015`, `0xA0000000`, and `0xB0000000` appear interleaved with register/value pairs and are therefore part of the table interpreter contract.

Risks:
- The table format is fragile: a missing marker, register/value misalignment, or wrong terminator can corrupt the interpreted programming sequence.
- Repeated writes to the same register are intentional-looking, e.g. `0x1E84`, `0x1D94`, `0x1830`, `0x4130`; deduplication would be unsafe.
- The chunk ends mid-entry in `rtw8822c_rf_a`, so the RF table cannot be validated as complete from this view.
- Numeric constants are opaque; review should compare against vendor data or adjacent driver tables rather than trying to reason from C syntax alone.

Study notes:
- Treat this file as hardware table data, not conventional algorithmic C.
- The key thing to understand is the table interpreter contract behind `RTW_DECL_TABLE_PHY_COND` and how conditional marker opcodes select chip/package/cut/config variants.
- For compiler/build research, this contributes large `static const` data objects and macro-generated table metadata; ABI risk is mostly data layout and symbol generation, not control flow.

### Chunk 2: `chunk-58077e24b5d2-00002-of-00005`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`

This chunk is a partial view of Realtek `rtw88` RTL8822C RF initialization data. It is almost entirely packed `u32` register/value tables, not executable control flow. The visible data closes the RF path A table, declares it with `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A);`, then begins `static const u32 rtw8822c_rf_b[]`.

Important visible symbols/configuration:
- `rtw8822c_rf_a`: RF path A table, ending in this chunk.
- `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A)`: macro registration/declaration hook for the RF A table.
- `rtw8822c_rf_b[]`: RF path B table starts here.
- Register/value pairs dominate: examples include `0x033`, `0x03E`, `0x03F`, `0x0EF`, `0x0EE`, `0x0ED`, `0x0B3`, `0x0B6`, `0x08E`.
- Repeated condition/control markers appear as packed words such as `0x8f000000`, `0x9f000001`, `0x91000001`, `0x93000015`, `0xA0000000`, `0xB0000000`; these gate different register values by some table interpreter condition set.
- Delay/no-op-like entries are visible as repeated `0x0FE` and `0xFFE` pairs.

Dependencies and integration role:
- The table depends on the driver’s RF table interpreter and `RTW_DECL_TABLE_RF_RADIO` macro, neither shown here.
- Integration is data-driven: these arrays are likely consumed by common rtw88 table-loading code to program RF registers for RTL8822C radio paths.
- The A/B split matters: path A has just been registered; path B is independently defined and contains similar but not identical RF values.

Risks:
- The values are opaque hardware programming constants; small edits can silently break RF behavior.
- Conditional marker ordering is critical. Values such as `0xA0000000`/`0xB0000000` appear to delimit conditional regions, so deleting or moving one entry could desynchronize the parser.
- There is heavy duplication across condition groups; copy/paste drift is hard to spot manually.
- The chunk starts and ends mid-table, so completeness, array boundaries, macro definitions, and parser semantics are not fully visible.

Study notes:
- Treat this as firmware-like register programming data, not normal C logic.
- Before modifying, identify the table grammar used by `RTW_DECL_TABLE_RF_RADIO` and the RF table loader.
- Compare RF A and RF B values only with the full file available; visible B starts similarly but diverges in registers such as `0x03F`, `0x08E`, and gated `0x0EE` sequences.
- Preserve exact ordering, sentinel/control words, and register/value pairing.

### Chunk 3: `chunk-58077e24b5d2-00003-of-00005`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`

This chunk is a partial view of a large RTW8822C hardware initialization/configuration table. No C symbol name is visible here; the content is an in-progress initializer made of 32-bit hex constants representing register/value writes and table-control markers.

Purpose: configure Realtek RTW8822C wireless hardware through dense register programming sequences. The visible table repeatedly writes indexed values through registers such as `0x033`, `0x03F`, `0x03E`, `0x030`, `0x063`, `0x08A`, `0x08B`, `0x0EE`, `0x0EF`, `0x0FE`, `0x01B`, `0x061`, and `0x062`.

Important configuration patterns:
- `0x033` appears to select an index or table entry, followed by `0x03F` or `0x03E` payload values.
- `0x0EF` toggles configuration banks/modes: visible values include `0x00010000`, `0x00020000`, `0x00004000`, `0x00000200`, `0x00000080`, `0x00000040`, and reset value `0x00000000`.
- Conditional/control markers include repeated blocks beginning with values like `0x8f000000`, `0x9f000001`, `0x91000001`, `0x93000015`, `0xA0000000`, and `0xB0000000`. These gate different register sequences by hardware/package/cut/board condition in the table format, though the exact predicate mapping is not visible in this chunk.
- Large repeated sequences program ranges such as `0x0000000F..0x00000004`, then `0x1F..0x14`, `0x2F..0x24`, up through `0x5F..0x54`, suggesting multiple indexed calibration or gain tables.
- Later blocks program repeated `0x030` entries with encoded values like `0x00000233`, `0x00001233`, `0x00000334`, etc., likely table rows where upper nibbles encode row/channel/group and low bits encode per-condition settings.

Dependencies/integration role: this table is data consumed by RTW88 driver initialization logic elsewhere. It has no callable logic in the visible chunk, but its ordering and marker structure are part of the implicit ABI between the table generator/maintainer and the driver’s table interpreter.

Risks:
- Extremely high duplication makes manual edits error-prone; a single mistyped hex literal can silently alter hardware behavior.
- The chunk starts and ends mid-table, including a final truncated-looking `0x0`, so correctness cannot be judged from this fragment alone.
- Conditional markers and register writes are not self-documenting; review requires knowing the Realtek table interpreter and register definitions.
- Because this is compiled static data, malformed row alignment or missing terminators could affect runtime parsing rather than causing compile-time errors.

Study notes: treat this file less like ordinary C and more like firmware-adjacent register script data. When studying changes, compare full blocks across condition markers, verify index/value pair alignment, and check that mode-enable writes such as `0x0EF` are reset to `0x00000000` after scoped programming sequences.

### Chunk 4: `chunk-58077e24b5d2-00004-of-00005`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`

This chunk is mostly generated/static hardware configuration data for Realtek `rtw88` RTL8822C. It begins in the middle of a large RF radio table and shows the end of the RF path B table, then starts transmit-power limit tables.

Important visible symbols:

- `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B);` declares/registers the preceding RF radio table for path `B`.
- `static const struct rtw_txpwr_lmt_cfg_pair rtw8822c_txpwr_lmt_type0[]` defines type 0 TX power limit rows.
- `RTW_DECL_TABLE_TXPWR_LMT(rtw8822c_txpwr_lmt_type0);` exposes the type 0 table to the rtw88 table framework.
- `static const struct rtw_txpwr_lmt_cfg_pair rtw8822c_txpwr_lmt_type5[]` starts another TX power limit table; the chunk ends before it completes.

The RF table is a dense register/value script. Visible register-like keys include `0x033`, `0x03F`, `0x03E`, `0x052`, `0x053`, `0x054`, `0x057`, `0x0EE`, `0x0EF`, `0x05C`, `0x067`, `0x0D3`, `0x043`, `0x059`, `0x05A`, `0x05B`, `0x001`, `0x092`, `0x08F`, and `0x088`. Repeated control words such as `0x8f000000`, `0x9f000001`, `0x91000001`, `0x93000015`, `0xA0000000`, and `0xB0000000` appear to delimit conditional configuration blocks, but their exact semantics are not visible in this chunk. A common pattern is selecting an index with `0x033` and then writing a value through `0x03F`.

The TX power rows use six fields per `rtw_txpwr_lmt_cfg_pair`. The exact field names are not visible, but the data clearly spans bands/rates/bandwidths/channel groups or channels and a final limit value. Values like `127` appear frequently and likely act as a sentinel or maximum/no-limit value in this table format. Type 0 contains broad entries for 2.4 GHz channels `1` through `14`, 5 GHz channels such as `36` through `165`, and grouped channel centers like `38`, `46`, `54`, `62`, `102`, `110`, `118`, `126`, `134`, `142`, `151`, and `159`. Type 5 is similar but shorter per channel group in the visible portion, using fewer rate/category indices such as `0`, `1`, `2`, `3`, `4`, `5`, and `9`.

Integration role: this file is not algorithmic code; it is calibration/regulatory/device configuration consumed by the wireless driver’s table-loading machinery. The declaration macros likely package static arrays with sizes and identifiers so probe/init or channel/power setup code can apply them to RTL8822C hardware.

Risks:

- Manual edits are high-risk because rows are positional, repetitive, and hardware-sensitive.
- The chunk starts and ends mid-structure, so table completeness and field meanings must be verified elsewhere before changing values.
- `127` sentinel-like values must not be treated as ordinary power limits without checking the table parser.
- RF register scripts use condition markers and register bank selectors; deleting or reordering repeated `0x033`/`0x03F` pairs could silently misprogram hardware.

Study notes: read the definitions of `struct rtw_txpwr_lmt_cfg_pair`, `RTW_DECL_TABLE_RF_RADIO`, and `RTW_DECL_TABLE_TXPWR_LMT` next. Then inspect the table parser that consumes `0x8f...`, `0xA0000000`, and `0xB0000000` markers to understand how these conditional RF blocks are selected.

### Chunk 5: `chunk-58077e24b5d2-00005-of-00005`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`

This chunk is a data-table section for the Realtek `rtw88` RTL8822C wireless driver. It contains static calibration and power-limit register programming data, with no executable control flow beyond macro declarations that expose the arrays to the driver’s table-loading machinery.

Important visible symbols:

- `rtw8822c_txpwr_lmt_type5`: tail end of a transmit-power limit table, followed by `RTW_DECL_TABLE_TXPWR_LMT(rtw8822c_txpwr_lmt_type5)`.
- `rtw8822c_dpk_afe_no_dpk`: register/mask/value triples for AFE setup when DPK is not active.
- `rtw8822c_dpk_afe_is_dpk`: alternate AFE setup when DPK is active.
- `rtw8822c_dpk_mac_bb`: MAC/baseband register tweaks used around DPK.
- `rtw8822c_array_mp_cal_init`: very large register/value sequence for MP calibration initialization.
- `RTW_DECL_TABLE_DPK(...)` and `RTW_DECL_TABLE_PHY_COND(..., rtw_phy_cfg_bb)`: registration-style macros tying the raw arrays to driver table consumers.

Dependencies visible in the chunk are Linux-style bit macros `BIT()`, `GENMASK()`, and `MASKDWORD`, plus rtw88-specific declaration macros. The arrays encode hardware register programming directly: examples include registers around `0x1830`, `0x4130`, `0x1b00`, `0x1b80`, and masks such as `BIT(7)`, `BIT(31)`, `GENMASK(11, 3)`, and full-word writes.

Integration role: this file acts as firmware-like static configuration for RTL8822C PHY/RF calibration. The DPK arrays appear to configure digital pre-distortion calibration paths, while `rtw8822c_array_mp_cal_init` initializes a large calibration engine/register block via repeated address/value pairs. The final `RTW_DECL_TABLE_PHY_COND(..., rtw_phy_cfg_bb)` indicates this table is consumed through the PHY/baseband configuration path.

Risks and maintenance concerns:

- The tables are opaque hardware constants; small numeric edits can silently break RF calibration, regulatory power behavior, or device bring-up.
- Array stride matters: DPK tables use register/mask/value triples, while `rtw8822c_array_mp_cal_init` uses register/value pairs. Mixing formats would corrupt programming.
- The chunk starts mid-table, so the full structure and declaration of `rtw8822c_txpwr_lmt_type5` are not visible here.
- Repeated writes to the same register, especially `0x1b80`, are intentional sequencing data and should not be deduplicated mechanically.

Study notes: read this as declarative hardware programming, not algorithmic C. The key questions for further study are where the `RTW_DECL_TABLE_*` macros expand, what loader interprets each table stride, and how `rtw_phy_cfg_bb` applies conditional PHY configuration.
