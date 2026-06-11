# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Chunk count: 8

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00001-of-00008_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00002-of-00008_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00003-of-00008_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00004-of-00008_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00005-of-00008_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00006-of-00008_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00007-of-00008_research.md` |
| 8 | 1835008-1835505 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c/chunk-cec899b710c9-00008-of-00008_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cec899b710c9-00001-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is a Realtek RTW89 RTL8852C hardware table source file. It contains static register programming data used to initialize/configure PHY baseband and RF/radio behavior for the 8852C device. The file is table-heavy rather than algorithmic: behavior is encoded as ordered `{address, value}` pairs in `struct rtw89_reg2_def` arrays.

Important visible symbols:

- `rtw89_8852c_phy_bb_regs`: large baseband PHY register initialization table.
- `rtw89_8852c_phy_bb_reg_gain`: PHY gain-related table, including high encoded addresses such as `0x10000`, `0x2010000`, etc.
- `rtw89_8852c_phy_radioa_regs`: radio path A register initialization table, visible but incomplete in this chunk.
- Includes: `"phy.h"`, `"reg.h"`, and `"rtw8852c_table.h"`.
- License permits GPL-2.0 or BSD-3-Clause.

The tables use many sentinel/control-looking entries such as `0xF0FF0000`, `0xF03300FF`, `0x80ff0000`, `0x903300ff`, `0xA0000000`, `0xB0000000`, often followed by repeated register writes. These appear to gate conditional configuration blocks or table interpretation modes, but the decoding logic is not visible in this chunk, so their exact semantics should be verified in the table loader/parser before modifying them.

Integration role: this file likely supplies chip-specific register data consumed by RTW89 PHY/RF initialization code via declarations in `rtw8852c_table.h`. The ordering of entries is significant because many registers are written repeatedly with different values, and some sequences appear to select indexed pages/register banks through writes like `0x033`, `0x03E`, `0x03F`, `0x0EF`, `0x0EE`, and `0x0EB`.

Risks:

- Manual edits are high risk: a single wrong constant, skipped sentinel, or reordered write can change RF calibration, gain tables, channel behavior, or power characteristics.
- Duplicate writes are intentional-looking and should not be deduplicated mechanically.
- The table mixes ordinary register addresses with encoded/meta addresses; tooling must understand `rtw89_reg2_def` table conventions.
- This chunk ends mid-array inside `rtw89_8852c_phy_radioa_regs`, so file-level exports and remaining radio/B/C tables are not visible here.

Study notes:

- Treat this as generated or vendor-calibrated hardware data unless proven otherwise.
- Before changing values, find the consumer of `struct rtw89_reg2_def` and the meaning of the `0xF...`, `0x8...`, `0x9...`, `0xA...`, `0xB...` control entries.
- Compare with adjacent RTL8852C table files or prior revisions only with care; apparent repetition may encode band/channel/path-specific variants.

### Chunk 2: `chunk-cec899b710c9-00002-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

Partial view of a Realtek `rtw89` RTL8852C PHY/RF table file. The chunk is almost entirely static register programming data: pairs of `{address_or_opcode, value}` intended to be consumed by driver table-loading code, not ordinary runtime logic.

Important visible symbol: `static const struct rtw89_reg2_def rtw89_8852c_phy_radiob_regs[]`, which begins after the preceding array closes. Its name indicates PHY radio path B initialization/calibration data for RTL8852C. The entries use RF/PHY register-like keys such as `0x005`, `0x0EF`, `0x033`, `0x03F`, `0x10030`, and mirrored `0x100xx` forms, plus high-bit control/condition markers such as `0x80010000`, `0x90020000`, `0x903f0001`, `0xA0000000`, and `0xB0000000`. The repeated `{marker, 0}, {0x40000000, 0}` patterns strongly suggest conditional table branches or section selectors interpreted by the rtw89 table loader.

Dependencies are implicit: this data depends on `struct rtw89_reg2_def` and the rtw89 register-table interpreter elsewhere in the driver. It also depends on hardware-specific meaning of these magic constants, including ordering, bank selection, and page/index writes through registers like `0x033`/`0x03F`.

Integration role: compiled as static const data into the kernel module, likely referenced by RTL8852C chip ops/config to initialize or calibrate radio B. The table appears to encode per-channel/per-band/per-path differences through repeated conditional blocks, with `A0000000`/`B0000000` delimiting alternate or common sections.

Risks: this is generated or vendor-derived hardware data with very little semantic self-documentation. A single changed value, removed sentinel, or reordered entry can silently break RF bring-up, power tables, or regulatory behavior. Because this chunk starts and ends mid-table context, do not reason about total array boundaries, table length, or all users from this excerpt alone.

Study notes: read this as data, not algorithm. Focus on the table interpreter contract before editing: which marker opcodes mean branch, mask, path, band, or channel selection. For review, compare mechanically against vendor sources or known-good dumps rather than hand-auditing individual hex constants.

### Chunk 3: `chunk-cec899b710c9-00003-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is a partial view of a large Realtek RTW89/RTW8852C hardware configuration table. The visible code is almost entirely initializer data: pairs of hexadecimal register-like addresses and values, with repeated blocks selected by marker values such as `0x80010000`, `0x90020000`, `0x90320001`, `0xA0000000`, `0xB0000000`, and `0x40000000`.

Purpose: the data appears to encode PHY/RF/baseband initialization or calibration programming for the RTW8852C wireless chipset. Most entries write values to compact register indices such as `0x030`, `0x033`, `0x03F`, `0x0EF`, `0x0EE`, `0x0EB`, `0x06A`, `0x06B`, `0x06F`, and later extended-looking registers such as `0x10030` and `0x100EE`.

Important visible configuration patterns:
- `0x030` is used heavily for ordered value streams, likely table-programmed coefficients or gain/threshold ladders.
- `0x033` often selects an index, followed by `0x03F` carrying the indexed value.
- `0x0EF`, `0x0EE`, `0x0EB`, and `0x100EE` look like page/bank/mode selectors around blocks of indexed writes.
- The repeated condition/header markers partition nearly identical sequences for many operating cases, likely bands/channels/rates/paths. The chunk shows special-case differences for selectors like `0x90150001` and `0x90160001`.
- Long `0x10030` sequences encode dense coefficient tables, with several variants repeated under different selectors.

Dependencies and integration role: no functions, structs, or declarations are visible in this chunk, so the consuming symbol cannot be identified from the prompt alone. The table clearly depends on an external RTW89 table interpreter that understands both ordinary register writes and high-bit control markers. Its integration role is data-driven hardware setup: driver code elsewhere likely iterates these pairs and emits register writes according to current chip, RF path, band, or channel conditions.

Risks:
- The data is opaque and highly repetitive; accidental single-value edits are hard to review and can silently break calibration or RF behavior.
- Marker pairs such as `{0x80010000, ...}, {0x40000000, ...}` appear structurally significant. Misordering or deleting them could change conditional application of large blocks.
- Since this is likely vendor-derived register programming, normal semantic validation is limited; byte-for-byte comparison against source data is important.
- The large static initializer affects driver object size and binary diff noise. Generated-table provenance matters for reproducibility.

Study notes:
- Treat this chunk as declarative hardware firmware/config data, not algorithmic C logic.
- To understand behavior, first locate the containing array name and the interpreter for table entries in nearby RTW89 code.
- When reviewing changes, compare block boundaries and repeated variants, not just individual values.
- The most useful reverse-engineering anchors are the selector registers `0x033`/`0x03F`, bank selectors `0x0EF`/`0x0EE`/`0x100EE`, and the high-bit control markers separating configuration cases.

### Chunk 4: `chunk-cec899b710c9-00004-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is almost entirely static calibration/configuration data for the Realtek RTW8852C wireless driver. It defines register-write tables, PHY/NCTL setup data, transmit-power-by-rate tables, thermal power tracking deltas, transmit shaping limits, and large regulatory transmit-power limit matrices.

Important visible symbols include `rtw89_8852c_phy_nctl_regs[]`, a `struct rtw89_reg2_def` register/value table for PHY NCTL initialization. It contains ordinary register writes such as `0x8000`, `0x8010`, `0x81xx/0x82xx`, large zero-filled/configured regions from roughly `0x9500` through `0xa35c`, and a dense instruction-like block from `0x8500` through `0x9208`. The preceding visible data is the tail of another register table, ending with sentinel-like writes such as `{0x0FE, 0x00000063}`; its symbol name is not visible in this chunk.

`rtw89_8852c_txpwr_byrate[]` provides per-rate transmit power offsets/configuration using `struct rtw89_txpwr_byrate_cfg`. The fields are not defined here, but entries encode grouped rate ranges and packed per-rate values such as `0x50505050`, `0x44484c50`, and zeroed groups.

The `_txpwr_track_delta_swingidx_*` arrays define signed swing-index correction curves for temperature/power tracking. Variants are split by band (`2g`, `5g`, `6g`), RF path or group (`a`, `b`, CCK A/B), and polarity (`_p`, `_n`). The shared `DELTA_SWINGIDX_SIZE` dependency fixes each curve length, visibly 30 entries.

`rtw89_8852c_tx_shape_lmt` and `rtw89_8852c_tx_shape_lmt_ru` encode transmit shaping limits by band, shaping mode, regulatory domain, and RU case. They depend on regulatory enum constants such as `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_CN`, `RTW89_UK`, and dimensions like `RTW89_BAND_NUM`, `RTW89_RS_TX_SHAPE_NUM`, and `RTW89_REGD_NUM`.

`rtw89_8852c_txpwr_lmt_2g` and the beginning of `rtw89_8852c_txpwr_lmt_5g` are large sparse multidimensional `s8` tables indexed by bandwidth, number of transmit chains, rate-section limit, beamforming state, regulatory domain, and channel index. Values look like quarter-dB or driver-specific power units; `127` appears repeatedly as a special limit/disabled/unbounded marker, but its exact meaning is not defined in this chunk.

Integration role: these tables are firmware/PHY-facing constants for RTW8852C bring-up, calibration, regulatory power enforcement, and rate-dependent TX power selection. They are data-only and rely on external table walkers and enum definitions elsewhere in the driver.

Risks and study notes: the tables are highly index-sensitive; changing enum order, dimension macros, channel maps, or sentinel semantics would silently corrupt behavior. Regulatory values are dense and safety-critical, so edits require source provenance and hardware/regulatory validation. The repeated register sequences and opaque packed fields are not self-describing; study should focus on the consumers of `rtw89_reg2_def`, `rtw89_txpwr_byrate_cfg`, and the TX power limit dimensions before modifying any values.

### Chunk 5: `chunk-cec899b710c9-00005-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is mostly regulatory transmit-power limit data for the Realtek RTW89 8852C wireless driver. It ends one large prior table of regional/channel limits, then defines `static const s8 rtw89_8852c_txpwr_lmt_6g[...]`, a 7-dimensional 6 GHz transmit power limit table.

Important visible symbol:

```c
static const s8 rtw89_8852c_txpwr_lmt_6g
	[RTW89_6G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM]
	[RTW89_BF_NUM][RTW89_REGD_NUM]
	[NUM_OF_RTW89_REG_6GHZ_POWER][RTW89_6G_CH_NUM]
```

The table is populated with C designated initializers keyed by bandwidth index, TX chain count, rate-section limit index, beamforming flag, regulatory domain, 6 GHz power type index, and channel index. Visible regulatory-domain selectors include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.

The values are signed 8-bit limits. Positive values dominate, but negative entries such as `-2` and `-4` appear in some 6 GHz rows, so the `s8` type is semantically important. The repeated `127` values appear to act as a sentinel or special limit marker for unavailable, blocked, or otherwise exceptional regulatory/channel combinations, but this chunk does not show the consumer that defines the exact meaning.

Dependencies are almost entirely macro and enum definitions from elsewhere in the RTW89 driver: dimension constants like `RTW89_6G_BW_NUM`, regulatory-domain indexes like `RTW89_FCC`, Linux integer type `s8`, and `NUM_OF_RTW89_REG_6GHZ_POWER`. This table has no executable logic in the visible chunk, but it is ABI/binary-relevant in the sense that it contributes large static read-only data to the driver object and must match the consuming lookup code’s expected dimension ordering exactly.

Integration role: the table likely feeds the RTW89 8852C transmit-power calculation path, constraining output power by band/channel, bandwidth, stream count, rate section, beamforming state, regulatory domain, and 6 GHz power class. The preceding visible table covers similar per-domain/channel data outside the newly declared 6 GHz table.

Risks and study notes: this is high-risk regulatory data because copy/paste or index mistakes can silently change allowed transmit power. The sparse designated initializer style helps avoid positional ambiguity, but the numeric indices are still opaque without the enum definitions. The main things to verify when studying adjacent chunks are the table name preceding this chunk, the lookup functions that consume `rtw89_8852c_txpwr_lmt_6g`, the exact meaning of `127`, and whether channel indexes map directly to 6 GHz channel numbers or to driver-local channel groups.

### Chunk 6: `chunk-cec899b710c9-00006-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is almost entirely static transmit-power-limit data for the Realtek `rtw89` 8852C wireless driver. It begins in the middle of a large designated initializer, closes that table, then defines 2.4 GHz and starts 5 GHz RU-specific power-limit tables.

Important visible symbols:

- `rtw89_8852c_txpwr_lmt_ru_2g`
  - Type: `static const s8`
  - Dimensions: `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`
  - Stores per-RU, per-transmit-chain-count, per-regulatory-domain, per-2G-channel power limits.
- `rtw89_8852c_txpwr_lmt_ru_5g`
  - Type: `static const s8`
  - Dimensions: `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]`
  - Same concept for 5 GHz channels; this chunk only shows its beginning.
- Regulatory-domain indices include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.

Dependencies are compile-time constants/types from the surrounding driver: `s8`, `RTW89_RU_NUM`, `RTW89_NTX_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, and the `RTW89_*` regulatory-domain enum values. The tables rely on C designated initializers, so unspecified cells default to zero.

Integration role: these arrays are calibration/regulatory data, not executable logic. They are likely consumed by 8852C transmit-power selection code elsewhere in the same driver family, keyed by RU allocation, number of TX streams, regulatory domain, band, and channel index. This chunk itself shows no call sites.

Risks and review points:

- `127` appears very frequently and likely acts as a sentinel or disabled/unbounded value, but that meaning must be confirmed in the lookup/interpretation code.
- Negative `s8` values such as `-30`, `-20`, `-6`, `-4`, and `-2` are intentional-looking limits or sentinels; consumers must preserve signed interpretation.
- Sparse designated initialization means missing entries silently become `0`, which may be a valid-looking but unintended power limit.
- The last index appears to be an internal channel table index, not necessarily the IEEE channel number.
- Regulatory correctness is data-sensitive: changing one domain/channel/RU value can affect legal transmit behavior.

Study notes: read this file as generated or vendor-derived policy data. The useful structure is in the dimensions and index conventions, not individual repeated constants. For changes, compare patterns by RU group, NTX index, regulatory domain, and channel-index ranges rather than editing isolated values by hand.

### Chunk 7: `chunk-cec899b710c9-00007-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is a data-heavy portion of the Realtek `rtw89` RTL8852C wireless PHY table source. It primarily defines transmit power limit tables and exposes several `const` table descriptors consumed by the rtw89 PHY/RF configuration path.

Purpose:
- Provides regulatory/channel-indexed transmit power limit data for RTL8852C, including 6 GHz RU power limits.
- Publishes PHY register table descriptors for BB, BB gain, RF path A/B, and NCTL programming.
- Publishes transmit power by-rate table metadata, transmit power tracking configuration, and TSSI DBW band-edge compensation data.

Important symbols and configuration:
- `rtw89_8852c_txpwr_lmt_ru_6g`: static signed 8-bit multidimensional 6 GHz RU transmit power limit table indexed by:
  - `RTW89_RU_NUM`
  - `RTW89_NTX_NUM`
  - `RTW89_REGD_NUM`
  - `NUM_OF_RTW89_REG_6GHZ_POWER`
  - `RTW89_6G_CH_NUM`
- Regulatory domains visible include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`.
- `127` is used repeatedly as a sentinel-like table value in power limit data, while valid limits include negative and positive signed values.
- `rtw89_8852c_phy_bb_table`, `rtw89_8852c_phy_bb_gain_table`, `rtw89_8852c_phy_radioa_table`, `rtw89_8852c_phy_radiob_table`, and `rtw89_8852c_phy_nctl_table` wrap raw register arrays into `struct rtw89_phy_table`.
- RF tables bind `rf_path` to `RF_PATH_A` / `RF_PATH_B` and set `.config = rtw89_phy_config_rf_reg_v1`.
- `rtw89_8852c_byr_table` binds `rtw89_8852c_txpwr_byrate` to `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852c_trk_cfg` maps band/path/sign-specific delta swing index arrays into `struct rtw89_txpwr_track_cfg`.
- `rtw89_8852c_tssi_dbw_table` begins TSSI band-edge DBW data for flat/low/mid/high cases; the chunk ends mid-initializer.

Dependencies:
- Relies on rtw89 core PHY types/macros such as `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_phy_tssi_dbw_table`, `ARRAY_SIZE`, RF path constants, TSSI band-edge constants, regulatory enums, and PHY loader/config functions.
- Depends on large register and calibration arrays defined elsewhere in the same file or prior chunks, such as `rtw89_8852c_phy_bb_regs`, `rtw89_8852c_phy_radioa_regs`, and `_txpwr_track_delta_swingidx_*`.

Integration role:
- This file acts as static calibration/configuration data for the RTL8852C device support path.
- The exported `const` descriptors are likely referenced by chip-info or PHY initialization code to program BB/RF registers, load transmit power tables, and configure power tracking/TSSI behavior.
- The regulatory power tables are ABI-adjacent in practice: incorrect constants can affect wireless compliance, device range, and calibration behavior even though they are compiled C data.

Risks:
- Dense designated initializers are hard to audit manually; off-by-one indexes or wrong regulatory-domain entries can silently alter power behavior.
- The `127` value appears special, so consumers must consistently interpret it; treating it as a normal dBm-like value would be dangerous.
- Sparse array initialization means unspecified cells default to zero, which may be meaningful and risky if a missing explicit entry was intended to be disabled.
- Table dimensions must stay synchronized with enum counts and channel-index definitions; enum growth can change layout expectations.
- Signed `s8` storage constrains values to `-128..127`, making `127` a natural sentinel but also the maximum representable signed value.

Study notes:
- Read the loader functions next, especially `rtw89_phy_load_txpwr_byrate` and the consumers of `txpwr_lmt_ru_6g`, to confirm unit scaling and sentinel handling.
- Map the numeric channel indexes (`0`, `2`, `4`, ..., `119`) to actual 6 GHz channel/group definitions before changing entries.
- Compare regulatory rows in groups; many entries are repeated, so generator provenance or table-generation scripts would be useful if available.
- Treat this chunk as partial: the TSSI DBW table continues beyond the provided text, and earlier table declarations are not visible here.

### Chunk 8: `chunk-cec899b710c9-00008-of-00008`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

Purpose: this chunk defines the default RFE parameter bundle for the Realtek RTW8852C device/table implementation.

Important symbol:

- `rtw89_8852c_dflt_parms`: exported/visible `const struct rtw89_rfe_parms` instance.
- It wires together per-band transmit power limit tables:
  - 2.4 GHz: `rtw89_8852c_txpwr_lmt_2g`, `rtw89_8852c_txpwr_lmt_ru_2g`
  - 5 GHz: `rtw89_8852c_txpwr_lmt_5g`, `rtw89_8852c_txpwr_lmt_ru_5g`
  - 6 GHz: `rtw89_8852c_txpwr_lmt_6g`, `rtw89_8852c_txpwr_lmt_ru_6g`
- It also references:
  - `rtw89_8852c_byr_table`
  - `rtw89_8852c_tx_shape_lmt`
  - `rtw89_8852c_tx_shape_lmt_ru`

Dependencies: this initializer depends on the definition of `struct rtw89_rfe_parms` and on the referenced table objects being defined elsewhere in the same file or compilation unit. The field layout requires nested members named `rule_2ghz`, `rule_5ghz`, `rule_6ghz`, and `tx_shape`, each with `.lmt` and `.lmt_ru` where applicable.

Integration role: this is a central aggregation point that binds RTW8852C regulatory/RFE transmit-power and shaping data into one default parameter object. Other driver code can consume this single struct instead of directly selecting individual per-band tables.

Risks: because all fields are raw pointers to static tables, a wrong table reference would silently apply incorrect limits or shaping behavior for an entire band. Missing or mismatched table definitions would fail at compile/link time. Structural changes to `struct rtw89_rfe_parms` could also break this designated initializer.

Study notes: this chunk is mostly declarative data wiring. The behavior is not in this snippet; the key thing to trace next would be where `rtw89_8852c_dflt_parms` is consumed and how `.lmt`, `.lmt_ru`, and `.byr_tbl` are interpreted by the rtw89 regulatory or transmit-power setup paths.
