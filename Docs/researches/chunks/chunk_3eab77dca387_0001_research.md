# Chunk Research: chunk_3eab77dca387_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c`
Line range: 1-8988

## Scope

This chunk is the first 8,988 lines of the Realtek `rtw89` RTL8851B table source. It contains no executable functions; it is a collection of static, generated-looking PHY/RF/NCTL register tables and transmit-power policy tables. The data is later wrapped by `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms` objects outside this requested line range.

The requested range starts at the file header and includes the opening includes, the complete baseband, baseband-gain, radio-A, NCTL, by-rate, thermal tracking, TX-shape, 2 GHz/5 GHz power-limit, and 2 GHz RU power-limit tables. It also includes only the beginning of `rtw89_8851b_txpwr_lmt_ru_5g`; the chunk stops at line 8988 while that 5 GHz RU limit initializer is still open.

## APIs And Data Defined

- Local includes:
  - `phy.h` supplies `struct rtw89_txpwr_byrate_cfg`, `struct rtw89_txpwr_track_cfg`, loader declarations, rate-section enums, and PHY table helper APIs.
  - `reg.h` supplies register constants used by downstream consumers, though this chunk itself mostly uses raw register addresses.
  - `rtw8851b_table.h` declares the exported table objects that are defined later in the same C file.
- PHY register payloads:
  - `rtw89_8851b_phy_bb_regs[]` spans lines 9-987 and is a baseband register/value table. It contains direct address/value pairs for BB initialization, with normal addresses such as `0x704`, `0x4000`, `0xC78`, and ending metadata-like writes around `0x0F0`, `0x0F4`, and `0x0F8`.
  - `rtw89_8851b_phy_bb_reg_gain[]` spans lines 989-1270 and is a gain table using `struct rtw89_reg2_def`. It begins with PHY conditional headline entries such as `0xF00100FF` through `0xF00600FF`, then groups gain values behind branch/select markers such as `0x800100ff`, `0x900200ff`, `0xA0000000`, and `0xB0000000`.
  - `rtw89_8851b_phy_radioa_regs[]` spans lines 1272-2251 and is the RF path-A radio table. It starts with conditional headlines for RF package/CV selection, then writes RF registers including `0x0EF`, `0x033`, `0x03E`, `0x03F`, `0x0FE`, and many `0x100xx` path-offset style addresses.
  - `rtw89_8851b_phy_nctl_regs[]` spans lines 2253-3245 and programs NCTL/control memory. It starts around `0x8000`/`0x8008`, includes threshold and sequence tables around `0xa400`, large zero/bitmap areas around `0x9500`-`0x982c`, microcode-like NCTL instruction words around `0x8500`-`0x8f94`, and ends by clearing `0x8080` and `0x8088`.
- By-rate transmit-power payloads:
  - `rtw89_8851b_txpwr_byrate[]` spans lines 3247-3283 and contains 35 `struct rtw89_txpwr_byrate_cfg` entries for the default RFE. Each row encodes `{ band, nss, rate_section, shf, len, packed_data }`; the loader later unpacks one byte per rate index.
  - `rtw89_8851b_txpwr_byrate_type2[]` spans lines 3285-3321 and mirrors the default table shape for RFE type 2, with several lower 2.4 GHz/5 GHz packed values.
- Thermal tracking payloads:
  - `_txpwr_track_delta_swingidx_5ga_n[][DELTA_SWINGIDX_SIZE]` and `_txpwr_track_delta_swingidx_5ga_p[][DELTA_SWINGIDX_SIZE]` define three 30-entry rows each for negative and positive 5 GHz path-A swing-index compensation.
  - `_txpwr_track_delta_swingidx_2ga_n[]`, `_txpwr_track_delta_swingidx_2ga_p[]`, `_txpwr_track_delta_swingidx_2g_cck_a_n[]`, and `_txpwr_track_delta_swingidx_2g_cck_a_p[]` define 30-entry 2 GHz OFDM/CCK path-A compensation arrays.
- TX-shape regulatory payloads:
  - `rtw89_8851b_tx_shape_lmt` maps `[RTW89_BAND_NUM][RTW89_RS_TX_SHAPE_NUM][RTW89_REGD_NUM]` to small shape indices. The visible nonzero cases are mainly FCC/IC shape selections for 2 GHz CCK/OFDM and 5 GHz OFDM.
  - `rtw89_8851b_tx_shape_lmt_ru` maps `[RTW89_BAND_NUM][RTW89_REGD_NUM]` for RU transmit shaping; FCC/IC use shape index `3`, while most listed regulatory domains use `0`.
- Power-limit regulatory payloads:
  - `rtw89_8851b_txpwr_lmt_2g` spans lines 3411-4927 and maps `[RTW89_2G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`.
  - `rtw89_8851b_txpwr_lmt_5g` spans lines 4929-6841 and maps `[RTW89_5G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]`.
  - `rtw89_8851b_txpwr_lmt_ru_2g` spans lines 6843-7602 and maps `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`.
  - `rtw89_8851b_txpwr_lmt_ru_5g` begins at lines 7604-7605 and continues beyond this chunk. Lines 7606-8988 cover initial RU/NTX/regulatory/channel entries up to `[2][1][RTW89_CN][21]`.

## Control Flow

There is no local runtime control flow in this chunk: no functions, branches, loops, callbacks, module metadata, or registration blocks are defined in lines 1-8988. The behavior is entirely data-driven by generic rtw89 consumers.

The eventual PHY initialization flow is external. Later `struct rtw89_phy_table` wrappers point at the four `rtw89_reg2_def` arrays, and generic PHY setup code walks each table with `rtw89_phy_init_reg()`. That walker first parses optional conditional headline entries, selects the matching RFE/CV case, then emits each selected register through the table's configured writer. For BB and NCTL tables the writer is the default BB register writer; for radio-A the wrapper later supplies `rtw89_phy_config_rf_reg_v1` and `RF_PATH_A`.

The by-rate flow is also external. Later `struct rtw89_txpwr_table` objects point at either `rtw89_8851b_txpwr_byrate` or `rtw89_8851b_txpwr_byrate_type2`. `rtw89_phy_load_txpwr_byrate()` iterates each `rtw89_txpwr_byrate_cfg`, creates a rate descriptor from `band`, `nss`, `rs`, and `shf`, then unpacks `len` bytes from `data` into the device's by-rate power cache.

The regulatory power-limit flow is selected later through RFE parameters. The default RFE points at the default by-rate table plus the 2 GHz/5 GHz limit and RU limit arrays from this chunk. RFE type 2 uses alternate arrays that start after this chunk, but shares the TX-shape arrays defined here. Runtime channel/power code indexes these arrays by band, bandwidth, transmit-chain count, rate section, beamforming state, regulatory domain, RU size, and channel index.

The thermal tracking flow is deferred to the exported `rtw89_8851b_trk_cfg` defined later. That object attaches the 5 GHz and 2 GHz path-A compensation arrays in this chunk; temperature tracking code then uses the selected positive/negative swing-index table according to band/path/rate family.

## State And Data Effects

- This chunk contributes read-only static data. It does not mutate `struct rtw89_dev`, hardware registers, firmware state, DMA memory, or kernel-visible wireless state by itself.
- When consumed later, the PHY/RF/NCTL arrays become hardware state changes:
  - BB register writes initialize RTL8851B baseband blocks, signal-processing thresholds, lookup tables, and miscellaneous control registers.
  - Gain table entries program conditional gain values selected by RFE/CV headline logic.
  - Radio-A entries program RF path-A only; no path-B table appears in this single-stream RTL8851B chunk.
  - NCTL entries program RF calibration/control sequencer data and leave control registers in a final disabled/idle-looking state at the end of the table.
- The TX power tables become software state inside rtw89 power caches and later hardware power programming:
  - by-rate packed bytes populate per-band/per-rate offsets;
  - power-limit tables constrain regulatory maximums by domain/channel/rate/BW/BF/RU;
  - values such as `127` are common sentinel-like maximum/disabled-limit values in the regulatory tables, while `0` appears heavily for unsupported chain/BW combinations.
- Static storage is file-local for the arrays visible in this chunk. External access is mediated by later non-static wrapper objects declared in `rtw8851b_table.h`; the arrays themselves are not externally linkable.

## Dependencies

- Type and macro dependencies:
  - `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, and regulatory dimensions are defined in `core.h`, included indirectly through local rtw89 headers.
  - `struct rtw89_txpwr_byrate_cfg` and `struct rtw89_txpwr_track_cfg` are defined in `phy.h`.
  - Array dimensions depend on constants such as `RTW89_BAND_NUM`, `RTW89_RS_TX_SHAPE_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, `RTW89_RU_NUM`, and `DELTA_SWINGIDX_SIZE`.
  - Designated regulatory indexes depend on enums/macros such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, and `RTW89_UK`.
- Runtime consumer dependencies outside this chunk:
  - `rtw89_phy_init_reg()` interprets `rtw89_reg2_def` entries, including conditional headline and branch encodings embedded in the high bits of `addr`.
  - `rtw89_phy_config_rf_reg_v1`, `rtw89_phy_config_bb_reg`, and no-I/O/FW RF configuration helpers determine how register rows become direct writes or firmware H2C RF-register payloads.
  - `rtw89_phy_load_txpwr_byrate()` loads the by-rate arrays into `rtwdev->byr`.
  - TX power setters in the PHY and chip-specific code use `rtwdev->rfe_parms` to reach these regulatory arrays.
  - `rtw8851b.c` uses the later public table wrappers through chip-info structures and set-TX-power paths, including TX shape setup.
- Cross-file firmware/efuse dependencies:
  - RFE/CV selection for PHY tables depends on `rtwdev->efuse.rfe_type`, `rtwdev->hal.cv`, and sometimes `rtwdev->hal.acv`.
  - Regulatory indexing depends on region selection from regd/firmware/ACPI/efuse state.

## Risks And Invariants

- The table entries are order-sensitive. Register writes, RF page switches, NCTL sequencer programming, and condition markers must remain in the generated order; sorting or deduplicating equal-looking rows can change hardware behavior.
- `rtw89_reg2_def.addr` is overloaded. Some values are real hardware addresses and some are PHY package condition/control encodings such as `0xF...`, `0x8...`, `0x9...`, `0xA...`, and `0xB...`. Treating all rows as literal MMIO addresses would corrupt initialization.
- The radio table is path-specific. Its later wrapper uses `RF_PATH_A` and `rtw89_phy_config_rf_reg_v1`; applying the same rows as BB writes or to a non-existent path-B would be wrong for RTL8851B.
- The NCTL table has a large microcode-like region. It cannot be understood safely as independent register defaults; individual word changes may alter calibration/control flow inside the hardware sequencer.
- Power-limit array dimensions are strict ABI-like contracts with generic rtw89 code. Changing dimension order, enum values, or designated-index meaning can silently apply the wrong regulatory limit.
- Sparse designated initialization means omitted entries default to zero. In power tables, zero may mean a real low limit or an unsupported/unpopulated combination depending on the caller. Consumers must distinguish this from explicit `127` entries, which appear to be permissive/sentinel values.
- `s8` storage constrains power-limit and swing-index values. The visible tables use values within signed 8-bit range, but edits above `127` or below `-128` would truncate.
- The requested chunk ends in the middle of `rtw89_8851b_txpwr_lmt_ru_5g`. Any validation of brace balance, complete RU/channel coverage, or final regulatory entries requires the next chunk.

## Unresolved Cross-Chunk References

- `rtw89_8851b_txpwr_lmt_ru_5g` continues after line 8988. The next chunk must cover entries after `[2][1][RTW89_CN][21]`, the closing brace, and whether all RU/NTX/regulatory/channel combinations expected by generic 5 GHz RU limit code are represented.
- RFE type 2 power-limit arrays are outside this chunk: `rtw89_8851b_txpwr_lmt_2g_type2`, `rtw89_8851b_txpwr_lmt_5g_type2`, `rtw89_8851b_txpwr_lmt_ru_2g_type2`, and `rtw89_8851b_txpwr_lmt_ru_5g_type2` start after line 9121.
- Public wrapper objects are outside this chunk: `rtw89_8851b_phy_bb_table`, `rtw89_8851b_phy_bb_gain_table`, `rtw89_8851b_phy_radioa_table`, `rtw89_8851b_phy_nctl_table`, `rtw89_8851b_byr_table`, `rtw89_8851b_byr_table_type2`, `rtw89_8851b_trk_cfg`, `rtw89_8851b_dflt_parms`, `rtw89_8851b_rfe_parms_type2`, and `rtw89_8851b_rfe_parms_conf`.
- Chip-info binding and runtime call sites are outside this file chunk. The next reports should confirm exactly how `rtw8851b.c` references the public wrappers during probe, PHY init, RF init, NCTL init, TX power setup, and RFE selection.
- Firmware override handling is outside this chunk. Generic firmware element loading can replace table data at runtime, so these built-in arrays are the fallback/static payloads rather than necessarily the only data source.
