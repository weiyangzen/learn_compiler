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
