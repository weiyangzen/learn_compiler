# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c/chunk-de708640d76e-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c/chunk-de708640d76e-00002-of-00003_research.md` |
| 3 | 524288-748750 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c/chunk-de708640d76e-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-de708640d76e-00001-of-00003`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`

This chunk is a Realtek `rtw89` RTL8852B PHY/radio initialization table source. It contains no executable logic in the visible portion, only large `static const struct rtw89_reg2_def` arrays of register/value pairs used to program baseband and radio hardware state.

Important visible symbols:

- `rtw89_8852b_phy_bb_regs`: large baseband register table, mostly 32-bit address/value writes.
- `rtw89_8852b_phy_bb_reg_gain`: compact gain-related table with encoded addresses such as `0x1000000`, `0x1010010`, etc.
- `rtw89_8852b_phy_radioa_regs`: radio path A initialization/calibration table.
- `rtw89_8852b_phy_radiob_regs`: radio path B table begins here but is truncated in this chunk.

Dependencies are local driver headers: `phy.h`, `reg.h`, and `rtw8852b_table.h`. The only visible type dependency is `struct rtw89_reg2_def`; the arrays are `static`, so direct use must be elsewhere in this same translation unit, likely in code not present in this chunk.

Integration role: this file is firmware-adjacent hardware bring-up data for the RTL8852B wireless PHY. The ordering is significant: there are repeated writes to the same addresses, bank/page selector writes such as repeated `0x704`, mirrored path writes such as `0x58xx`/`0x78xx`, and staged ramp-like sequences to `0x586C` and `0x786C`. The radio tables also contain non-normal-looking high-bit entries such as `0xF0010000`, `0x80010000`, `0x90020000`, `0xA0000000`, `0xB0000000`, and `0x40000000`; these appear to be table-control encodings rather than plain register addresses, but their exact semantics are not visible here.

Risks: this is dense vendor calibration data with little semantic labeling. Duplicate addresses and repeated blocks should not be “deduplicated” casually because writes may depend on timing, page selection, RF path, or table interpreter state. A typo in either address or value could silently break RF init, gain calibration, regulatory behavior, or path A/B symmetry. The chunk ends mid-`rtw89_8852b_phy_radiob_regs`, so completeness, public descriptors, and array consumers are not visible.

Study notes: treat the arrays as ordered scripts, not maps. Compare path A and path B blocks structurally before editing, and preserve sentinel/control entries. For binary-size/ABI awareness, this chunk contributes large `.rodata` tables to the kernel object but exposes no visible external symbol or callable ABI in the provided portion.

### Chunk 2: `chunk-de708640d76e-00002-of-00003`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`

This chunk is almost entirely static calibration/configuration data for the Realtek `rtw89` 8852B wireless PHY and transmit power logic. It starts in the middle of a prior register/value table, then defines several visible tables used to initialize PHY/NCTL state and constrain TX power by rate, band, chain/path, regulatory domain, bandwidth, and channel.

Important visible symbols:

- `rtw89_8852b_phy_nctl_regs`: `static const struct rtw89_reg2_def[]` containing register/value pairs for PHY NCTL initialization. It programs low addresses like `0x8000` through `0x82e4`, clears large contiguous address ranges (`0x8d00` through `0x94bc`, `0xa220` through `0xa7bc`), then writes what looks like NCTL instruction/data memory around `0x8500` to `0x8cb4`.
- `rtw89_8852b_txpwr_byrate`: `static const struct rtw89_txpwr_byrate_cfg[]` with compact per-rate packed power values such as `0x50505050`, `0x484c5050`, and `0x34383c40`.
- `_txpwr_track_delta_swingidx_*`: signed `s8` delta swing index tables split by band/path/polarity, e.g. `5gb_n`, `5gb_p`, `5ga_n`, `5ga_p`, `2gb_n`, `2gb_p`, CCK-specific `2g_cck_*`. These depend on `DELTA_SWINGIDX_SIZE` for 5G matrix widths.
- `rtw89_8852b_tx_shape_lmt` and `rtw89_8852b_tx_shape_lmt_ru`: regulatory transmit-shape limit tables indexed by band, shape/RU mode, and regulatory domain.
- `rtw89_8852b_txpwr_lmt_2g`: large sparse designated-initializer table indexed by 2G bandwidth, NTX count, rate-section limit, beamforming flag, regulatory domain, and 2G channel. The chunk ends while this table is still in progress.

Dependencies visible by use include kernel integer aliases `u8`/`s8`, structs `rtw89_reg2_def` and `rtw89_txpwr_byrate_cfg`, and many `RTW89_*` dimension and regulatory macros such as `RTW89_BAND_NUM`, `RTW89_REGD_NUM`, `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

Integration role: these tables are not executable driver logic themselves, but they are ABI-like hardware data: callers elsewhere in the driver will consume them to write exact register sequences and apply regulatory/power constraints. The sparse designated initializers make the array indices part of the contract with shared `rtw89` enums.

Risks and study notes:

- The register tables are brittle: a single wrong address/value pair can silently change RF/PHY behavior.
- The many condition-looking entries in the preceding table (`0x80010000`, `0x90020000`, `0xA0000000`, `0xB0000000`, etc.) likely rely on a table interpreter; changing ordering may matter.
- Dimension macros must match the initializer shapes. Enum reordering for regulatory domains or rate sections would reinterpret existing values.
- `127` appears frequently as an explicit TX power table value; treat it as meaningful data, not filler.
- The chunk is partial, so the full symbol set, includes, exports, and final references are not visible here.

### Chunk 3: `chunk-de708640d76e-00003-of-00003`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`

This chunk is table-driven PHY/RF and transmit-power configuration for the Realtek RTW8852B wireless driver. It is a partial view starting inside an existing 2.4 GHz power-limit table, then defines 5 GHz power limits, RU-specific power limits, PHY register table descriptors, transmit-power tracking configuration, and default RFE parameter wiring.

Important visible symbols:

- `rtw89_8852b_txpwr_lmt_5g`: static `s8` multidimensional table indexed by bandwidth, TX chain count, rate-section limit, beamforming, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_2g`: RU transmit-power limits for 2.4 GHz, indexed by RU type, TX count, regulatory domain, and 2.4 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_5g`: RU transmit-power limits for 5 GHz, indexed by RU type, TX count, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, `rtw89_8852b_phy_radiob_table`, `rtw89_8852b_phy_nctl_table`: exported `rtw89_phy_table` descriptors wrapping earlier register arrays and sizes.
- `rtw89_8852b_byr_table`: static `rtw89_txpwr_table` binding by-rate power data to `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852b_trk_cfg`: exported transmit-power tracking config mapping band/path/sign-specific delta swing tables.
- `rtw89_8852b_dflt_parms`: exported default RFE parameter aggregate connecting by-rate table, 2 GHz/5 GHz limit tables, RU limit tables, and TX shape limit tables.

Dependencies are mostly driver-local constants and structs: `RTW89_*` table dimensions, regulatory-domain enum values such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_CN`, RF path constants `RF_PATH_A/B`, `ARRAY_SIZE`, and config/load callbacks such as `rtw89_phy_config_rf_reg_v1` and `rtw89_phy_load_txpwr_byrate`. Several referenced arrays are outside this chunk, including PHY register arrays, by-rate power data, delta swing tables, and TX shape limit tables.

Integration role: these constants are the data payload consumed by the rtw89 PHY/power-management code for RTW8852B. The final `rtw89_8852b_dflt_parms` is the central visible export tying regulatory power limits and shaping rules into the chip/RFE configuration path, while the `rtw89_phy_table` objects expose hardware register programming sequences for baseband, RF path A/B, gain, and NCTL setup.

Risks and maintenance notes:

- The tables are dense, regulatory-sensitive data. A wrong index or value can affect legal transmit limits or disable/over-limit specific channels.
- Sparse designated initializers imply unspecified entries default to zero; that may be meaningful, so adding dimensions or changing enum ordering is high risk.
- The repeated `127` value appears to act as a special sentinel in many restricted channel/domain positions, but its exact meaning is not defined in this chunk.
- The table dimensions must stay aligned with consumer indexing macros; mismatches would compile only if dimensions still fit but may produce wrong runtime behavior.
- Because this is static const kernel data, size and placement matter less than correctness, but large arrays still contribute to `.rodata`.

Study notes: read this file alongside the enum/dimension definitions for `RTW89_*_NUM`, regulatory-domain constants, and the PHY power-limit lookup code. For practical review, focus on how channel indices map to real 2.4/5 GHz channels, what unit the `s8` values use, and how consumers interpret `127`, zero, and missing entries.
