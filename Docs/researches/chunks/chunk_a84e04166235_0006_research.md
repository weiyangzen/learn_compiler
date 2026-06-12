# Chunk Research: chunk_a84e04166235_0006

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 37912-45617

## Scope

This chunk is a data-heavy middle slice of the RTL8852A table source. It starts inside `rtw89_8852a_phy_radiob_regs[]`, finishes that RF path-B register-programming table at line 42244, defines the full `rtw89_8852a_phy_nctl_regs[]` table at lines 42246-43283, defines TX power by-rate and thermal tracking tables at lines 43285-43378, defines the complete 2 GHz TX power limit table at lines 43380-45568, and begins the 5 GHz TX power limit table at lines 45570-45617.

## APIs And Export Surface

The chunk itself defines mostly `static const` arrays, except the TX power limit arrays are file-local by declaration style but later referenced by exported/default parameter structs in the same translation unit. The externally visible objects are constructed after this chunk:

- `rtw89_8852a_phy_radiob_table` points at `rtw89_8852a_phy_radiob_regs` with `rf_path = RF_PATH_B`.
- `rtw89_8852a_phy_nctl_table` points at `rtw89_8852a_phy_nctl_regs` with a don't-care RF path.
- `rtw89_8852a_byr_table` wraps `rtw89_8852a_txpwr_byrate` and uses `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852a_trk_cfg` exposes all `_txpwr_track_delta_swingidx_*` arrays to 8852A RFK/TSSI code.
- `rtw89_8852a_dflt_parms` points `rule_2ghz.lmt` to `rtw89_8852a_txpwr_lmt_2g`; its `rule_5ghz.lmt` target starts in this chunk but is completed by a later chunk.

The table header exports the wrapper/configuration objects, not the raw arrays. The raw array type contracts come from `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, and `struct rtw89_txpwr_byrate_cfg`.

## Control Flow

There is no executable function body in this chunk; control flow is encoded as table order and table dimensions.

For RF and NCTL initialization, generic PHY code iterates `struct rtw89_phy_table` entries in order through `rtw89_phy_init_reg()`. That code first treats leading entries whose encoded addresses look like PHY condition headlines as a condition-selection block, using EFUSE RFE type and chip cut/version to choose a matching target. The RF-B rows visible at the beginning continue a long conditional register stream using pseudo-addresses such as `0x80010000`, `0x90010001`, `0x40000000`, `0xA0000000`, and `0xB0000000` around real RF register writes. After the chosen condition target is found, the generic walker passes normal rows to the table's config callback.

`rtw89_8852a_phy_nctl_regs[]` is consumed by `rtw89_phy_init_rf_nctl()`: the driver preinitializes/reset-checks NCTL, chooses either firmware-provided NCTL elements or `chip->nctl_table`, then applies this table with the BB register config callback. The table ends by toggling `0x8080` and clearing `0x8088`, which appear to act as NCTL load/commit or mode-control registers.

`rtw89_8852a_txpwr_byrate[]` is iterated by `rtw89_phy_load_txpwr_byrate()`. Each entry supplies band, NSS, rate section, starting rate index (`shf`), byte count (`len`), and a packed little-endian byte payload. The loader shifts `data` by 8 bits per byte and writes each raw by-rate value into the runtime `rtwdev->byr[band][0]` rate tree.

Thermal tracking tables are selected in `rtw8852a_rfk.c` by channel subband and RF path. 2 GHz selects `2ga`/`2gb`; 5 GHz band 1, 3, and 4 select rows 0, 1, and 2 of the 5 GHz arrays. The RFK code expands each 30-entry `DELTA_SWINGIDX_SIZE` table into 64 thermal-offset slots, negating the down table for lower slots and using the up table for upper slots, with the last entry repeated when the thermal delta exceeds 29.

TX power limits are read by `rtw89_phy_read_txpwr_limit()`. The code indexes the multidimensional arrays by bandwidth, TX count, rate section, beamforming state, regulatory domain, and channel index. If a regulatory-domain-specific cell is zero, it falls back to the `RTW89_WW` cell. The resulting RF-domain limit is converted to MAC units and combined with SAR, TPE constraint, and optional antenna-gain offsets.

## State And Data Shape

The RF-B section in this chunk is append-only static register programming data. Its correctness depends on exact ordering because condition selectors and write rows are interleaved. The array is later exposed with `ARRAY_SIZE`, so no explicit length field is maintained in this chunk.

The NCTL table has several recognizable phases:

- Early NCTL/control setup at `0x8000` through the low `0x82xx` ranges.
- A large zero-initialization region spanning many contiguous addresses from roughly `0x8d00` through `0x94bc`.
- Calibration/lookup payloads at `0x9f04` through `0x9f2c`.
- A dense microcode-like or sequencer payload from `0x8500` through `0x8c0c`.
- Final control writes at `0x8080` and `0x8088`.

The by-rate table has 25 entries. Values such as `0x50505050`, `0x484c5050`, `0x44484c50`, and `0x34383c40` encode four signed/unsigned byte-sized raw power offsets or limits per entry. Two CCK-related rows use zero data.

The thermal tracking tables have fixed `DELTA_SWINGIDX_SIZE == 30`. There are separate positive and negative swing-index tables for path A and path B, for 2 GHz OFDM/CCK and 5 GHz subbands. The 5 GHz arrays have three rows, matching the subband indexing visible in the RFK consumer.

`rtw89_8852a_txpwr_lmt_2g` has dimensions:

`[RTW89_2G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`

It is fully contained in this chunk and uses sparse designated initializers. Unspecified cells default to zero, which is semantically important because zero triggers fallback in the read path. Values include normal power limits such as 34, 40, 52, 56, 68, and sentinel-like high values such as 127. The table covers many regulatory domains, including `RTW89_WW`, `FCC`, `ETSI`, `MKK`, `IC`, `KCC`, `ACMA`, `CHILE`, `UKRAINE`, `MEXICO`, `CN`, `QATAR`, and `UK`.

`rtw89_8852a_txpwr_lmt_5g` begins at line 45570. This chunk only shows its declaration and initial `RTW89_WW` entries for bandwidth index 0, one TX path, rate sections 1 and the beginning of 2. The rest of the 5 GHz limits are in later chunks.

## Dependencies

Compile-time dependencies include:

- `rtw8852a_table.h` and its inclusion of `core.h`.
- `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, and `struct rtw89_rfe_parms` from `core.h`.
- `struct rtw89_txpwr_byrate_cfg` and `struct rtw89_txpwr_track_cfg` from `phy.h`.
- Dimension and enum constants such as `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, and `DELTA_SWINGIDX_SIZE`.
- Regulatory-domain enum values such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

Runtime dependencies include the chip-info wiring in `rtw8852a.c`, firmware element override paths for RF/NCTL tables, EFUSE RFE/cut-version state for condition selection, regulatory state for TX power domain choice, SAR/TPE constraints, and RFK/TSSI thermal state.

## Risks

The largest risk is silent semantic drift in generated table data. The compiler validates array dimensions and initializer syntax, but it cannot validate whether a register/value pair, condition headline, regulatory limit, or packed by-rate byte is correct for RTL8852A hardware.

The RF-B rows at the chunk start are inside an already-open table. A split or merge error around line 37912 could remove the opening declaration from context or make condition blocks unbalanced. Because the generic parser uses encoded pseudo-addresses for condition flow, a single misplaced selector row can cause many following RF writes to apply to the wrong RFE/CV case.

The NCTL table contains long contiguous zero writes and dense opaque sequencer payloads. These are easy to truncate or reorder during regeneration. The final `0x8080`/`0x8088` writes are especially stateful because they look like control toggles after payload loading.

The by-rate loader trusts `cfg->len`, `cfg->shf`, `cfg->band`, `cfg->nss`, and `cfg->rs`. Incorrect rows may write valid memory but wrong runtime rate descriptors. Values are packed into `u32`, so `len` must stay at or below four for this table form.

The thermal arrays must remain exactly 30 entries long and aligned with RFK's path/subband selection. Missing or reordered rows would not necessarily fail compilation but would alter TSSI compensation over temperature.

The TX power limit tables use zero as both a C default and a runtime fallback signal. An omitted regulatory-specific initializer is not equivalent to an explicit low limit; it means "try WW fallback." Conversely, explicitly setting a low nonzero value prevents fallback and can reduce power. The frequent `127` values likely mean an effectively unbounded/default cap in this data format, so treating them as ordinary dBm values would be wrong.

The chunk ends inside `rtw89_8852a_txpwr_lmt_5g`. Any chunk merge must preserve continuity with later lines before compiling or reviewing the full 5 GHz table.

## Unresolved Cross-Chunk References

- The declaration of `rtw89_8852a_phy_radiob_regs[]` starts before this chunk at line 21601; this chunk only covers its tail from line 37912 through closure at line 42244.
- The exported wrapper objects for the raw arrays are after this chunk at lines 50955-51011.
- The complete `rtw89_8852a_txpwr_lmt_5g` table continues after line 45617 and closes in a later chunk.
- RU TX power limit arrays `rtw89_8852a_txpwr_lmt_ru_2g` and `rtw89_8852a_txpwr_lmt_ru_5g` are later in the same file and are referenced by `rtw89_8852a_dflt_parms`, but are not visible in this chunk.
- File-level purpose, complete default RFE parameter wiring, and final table export consistency require merging this chunk with prior and later chunks.
