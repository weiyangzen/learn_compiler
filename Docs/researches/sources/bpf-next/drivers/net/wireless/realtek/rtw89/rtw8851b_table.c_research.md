# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c/chunk-ed218baed506-00001-of-00002_research.md` |
| 2 | 262144-454052 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c/chunk-ed218baed506-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ed218baed506-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c`

This chunk is a partial view of a Realtek `rtw89` RTL8851B PHY/table source file. The visible code is almost entirely static calibration, initialization, and regulatory power data used by the driver rather than executable logic.

**Purpose:**  
Provides RTL8851B-specific hardware programming tables for baseband, RF radio path A, NCTL microcode/configuration, TX power by rate, TX power tracking deltas, transmit shaping limits, and regulatory/channel power limits for 2.4 GHz and 5 GHz operation.

**Important symbols/configuration:**

- `rtw89_8851b_phy_bb_regs`: large ordered list of `{ register, value }` baseband writes using `struct rtw89_reg2_def`.
- `rtw89_8851b_phy_bb_reg_gain`: gain table with pseudo/control keys such as `0xF00100FF`, `0x800100ff`, `0xA0000000`, likely interpreted by shared rtw89 table-loading logic.
- `rtw89_8851b_phy_radioa_regs`: radio path A register programming table, including repeated writes to selector-like registers such as `0x033`, `0x03E`, `0x03F`, `0x0EF`, `0x0EE`, and `0x0ED`.
- `rtw89_8851b_phy_nctl_regs`: NCTL configuration and apparent embedded control/program words across `0x8000`-range and related addresses.
- `rtw89_8851b_txpwr_byrate` and `rtw89_8851b_txpwr_byrate_type2`: per-rate packed TX power configuration entries using `struct rtw89_txpwr_byrate_cfg`.
- `_txpwr_track_delta_swingidx_*`: signed temperature/power tracking delta swing-index tables for 2G, 5G, and 2G CCK path A.
- `rtw89_8851b_tx_shape_lmt` and `rtw89_8851b_tx_shape_lmt_ru`: transmit shaping limits indexed by band, shape/RU, and regulatory domain.
- `rtw89_8851b_txpwr_lmt_2g`, `rtw89_8851b_txpwr_lmt_5g`: large regulatory TX power limit matrices by bandwidth, TX chain count, rate-section limit, beamforming, regulatory domain, and channel index.
- `rtw89_8851b_txpwr_lmt_ru_2g`, `rtw89_8851b_txpwr_lmt_ru_5g`: RU-specific regulatory TX power limits.

**Dependencies:**  
The chunk includes `phy.h`, `reg.h`, and `rtw8851b_table.h`. It depends heavily on Realtek driver types and constants including `rtw89_reg2_def`, `rtw89_txpwr_byrate_cfg`, `RTW89_BAND_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, `RTW89_RU_NUM`, `RTW89_NTX_NUM`, and regulatory IDs such as `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_CN`, and `RTW89_WW`.

**Integration role:**  
This file is a chip data provider for the RTL8851B path of the `rtw89` wireless driver. Shared PHY/RF setup code likely consumes these arrays to program hardware during bring-up, calibration, channel changes, TX power configuration, and regulatory enforcement. The ordering of register writes appears significant, especially where the same register is written repeatedly to select pages, banks, or table rows before writing associated data.

**Risks:**  

- These are opaque hardware tables; small value, index, or ordering mistakes can cause radio malfunction, regulatory violations, poor calibration, or boot-time PHY failures.
- Repeated writes to the same register are intentional-looking and should not be deduplicated mechanically.
- Many arrays use multidimensional designated initializers; index constants must match the exact enum/layout expected by consumers.
- Power-limit value `127` appears widely used as a sentinel or special limit value, but the chunk does not define its meaning.
- This is chunk `00001-of-00002`; exported table descriptors or references tying these static arrays into the driver may be in the unavailable portion.

**Study notes:**  
Treat this file as generated/vendor calibration data unless changing it with matching upstream/vendor evidence. When reviewing changes, compare exact register/value sequences, array dimensions, regulatory-domain coverage, and channel-index alignment rather than trying to infer semantics from individual hex constants.

### Chunk 2: `chunk-ed218baed506-00002-of-00002`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c`

This chunk is mostly static calibration and regulatory transmit-power data for Realtek `rtw89` 8851B wireless hardware. It defines “type2” 2.4 GHz and 5 GHz transmit power limit tables, RU transmit power limit tables, then wires those tables into exported PHY/RFE configuration structures.

Important symbols:
- `rtw89_8851b_txpwr_lmt_2g_type2`: 2.4 GHz power limits indexed by bandwidth, transmit chain count, rate-section limit, beamforming mode, regulatory domain, and 2G channel index.
- `rtw89_8851b_txpwr_lmt_5g_type2`: equivalent 5 GHz limit table, with sparse 5G channel-index entries.
- `rtw89_8851b_txpwr_lmt_ru_2g_type2` / `rtw89_8851b_txpwr_lmt_ru_5g_type2`: OFDMA RU-specific transmit power limits indexed by RU size/type, NTX, regulatory domain, and channel index.
- `rtw89_8851b_phy_bb_table`, `rtw89_8851b_phy_bb_gain_table`, `rtw89_8851b_phy_radioa_table`, `rtw89_8851b_phy_nctl_table`: exported PHY register-table descriptors.
- `rtw89_8851b_trk_cfg`: transmit-power tracking configuration binding delta swing index arrays for 2G/5G and CCK paths.
- `rtw89_8851b_dflt_parms`: default exported RFE parameters using non-type2 power tables.
- `rtw89_8851b_rfe_parms_type2`: static RFE parameter set selecting the type2 by-rate and regulatory limit tables.
- `rtw89_8851b_rfe_parms_conf[]`: exported selector table mapping `.rfe_type = 2` to `rtw89_8851b_rfe_parms_type2`, terminated by an empty sentinel.

Dependencies visible in this chunk are kernel/driver constants and helpers: `s8`, `ARRAY_SIZE`, `RF_PATH_A`, `RTW89_*` dimension and regulatory-domain constants, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_rfe_parms`, `struct rtw89_rfe_parms_conf`, `rtw89_phy_config_rf_reg_v1`, and `rtw89_phy_load_txpwr_byrate`. The actual register arrays and many non-type2 tables are referenced but not visible in this chunk.

Integration role: this file segment provides data consumed by the rtw89 PHY/RF initialization and transmit-power control paths. The exported table descriptors let other 8851B driver code load baseband, gain, radio-A, and NCTL register programming. The RFE parameter configuration selects the proper by-rate, per-band regulatory, RU, and transmit-shape limit tables for default and RFE type 2 hardware variants.

Risks:
- The multidimensional designated initializers are dense and easy to mis-index; a swapped dimension silently changes regulatory behavior.
- `127` appears frequently as a sentinel-like maximum/disabled/unlimited value, while `0` is also common for unsupported or inactive combinations. The exact semantics are not defined in this chunk, so edits require checking the consuming code.
- Sparse 5 GHz channel indices rely on `RTW89_5G_CH_NUM` and channel-index mapping staying consistent.
- Regulatory-domain values differ by band/channel/RU; accidental copy/paste changes could affect compliance-sensitive transmit power.
- `rtw89_8851b_rfe_parms_conf[]` only exposes type `2` plus sentinel in this chunk; adding variants must preserve sentinel termination.

Study notes:
- Read table dimensions from left to right before interpreting any value: bandwidth/RU, NTX, rate-section, BF, regulatory domain, channel.
- Separate normal transmit limits from RU limits; RU tables have fewer dimensions and apply to OFDMA resource units.
- The visible data is configuration, not executable logic. The main behavior comes from how `rtw89_phy_load_txpwr_byrate`, PHY table loading, and RFE selection consume these pointers elsewhere.
- Treat values as calibrated/regulatory data rather than tunable constants unless backed by vendor data or consuming-code validation.
