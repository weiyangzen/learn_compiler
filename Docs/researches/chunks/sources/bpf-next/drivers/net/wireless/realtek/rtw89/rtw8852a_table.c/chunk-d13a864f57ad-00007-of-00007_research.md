## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`

This chunk is the tail of a Realtek `rtw89` 8852A PHY/table source file. The visible code is almost entirely static calibration and regulatory transmit-power data, plus exported table descriptors that bind those arrays into the driver’s PHY/RFE configuration path.

Important visible symbols:

- `rtw89_8852a_txpwr_lmt_5g`: preceding initializer tail, a large 5 GHz transmit-power limit table indexed by multiple dimensions including band/channel grouping, TX count, bandwidth/beamforming-like selectors, regulatory domain, and 5 GHz channel index.
- `rtw89_8852a_txpwr_lmt_ru_2g`: 2.4 GHz resource-unit transmit-power limit table with shape `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`.
- `rtw89_8852a_txpwr_lmt_ru_5g`: 5 GHz resource-unit transmit-power limit table with shape `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]`.
- `rtw89_8852a_phy_bb_table`, `rtw89_8852a_phy_radioa_table`, `rtw89_8852a_phy_radiob_table`, `rtw89_8852a_phy_nctl_table`: exported `struct rtw89_phy_table` descriptors that expose register arrays from earlier in the file. `radioa` and `radiob` set `rf_path` to `RF_PATH_A` and `RF_PATH_B`; BB/NCTL mark RF path as “don’t care”.
- `rtw89_8852a_byr_table`: static `struct rtw89_txpwr_table` wrapping `rtw89_8852a_txpwr_byrate` and using `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852a_trk_cfg`: exported transmit-power tracking configuration, mapping temperature/power tracking delta swing index arrays for 2 GHz, 5 GHz, path A/B, positive/negative deltas, and CCK-specific 2 GHz tables.
- `rtw89_8852a_dflt_parms`: exported default RFE parameters tying by-rate power data and 2 GHz/5 GHz limit tables into `.rule_2ghz` and `.rule_5ghz`.

Dependencies visible in this chunk are mostly driver-local types/macros: `s8`, `ARRAY_SIZE`, `RTW89_*` dimension/regulatory constants, `RF_PATH_A/B`, `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_rfe_parms`, and `rtw89_phy_load_txpwr_byrate`. The actual register arrays and earlier power tables are referenced but not visible here.

Integration role: this file acts as immutable chip-specific data for RTL8852A. Runtime PHY initialization can consume the exported PHY table descriptors to program BB/RF/NCTL registers, while power-control code can consume `rtw89_8852a_dflt_parms` and `rtw89_8852a_trk_cfg` to apply by-rate, regulatory, RU, and temperature-compensation limits.

Risks and maintenance notes:

- The multidimensional designated initializers are dense and easy to mis-index. Any change requires matching the exact semantic order of dimensions defined elsewhere.
- Values like `127` appear repeatedly as a sentinel or special maximum/disabled value, but this chunk does not define its meaning. Treat it as table data unless confirmed in the consuming code.
- Sparse initialization means unspecified entries default to zero. That may be intentional, but accidental omissions could silently reduce power or alter regulatory behavior.
- Regulatory-domain entries differ by channel and RU/NTX combination; copy/paste mistakes would be hard to detect by inspection.
- Because these are `s8` tables, all values must remain within signed 8-bit range. The visible max `127` is exactly the signed maximum.

Study notes: read this chunk as data wiring, not algorithmic logic. The most important learning path is to map each array dimension macro to its enum meaning, then inspect the consumers of `.lmt`, `.lmt_ru`, `.byr_tbl`, and `rtw89_txpwr_track_cfg` to understand how channel index, regulatory domain, TX path count, and RU selection become final transmit-power limits.
