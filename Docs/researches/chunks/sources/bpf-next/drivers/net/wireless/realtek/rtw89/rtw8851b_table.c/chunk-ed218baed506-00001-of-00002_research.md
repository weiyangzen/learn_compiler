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
