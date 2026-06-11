# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.c`
- Purpose: rtl8192ce RF6052-specific configuration and TX power programming.
- Important symbols: `rtl92ce_phy_rf6052_config()` chooses RF path count and loads radio tables; `rtl92ce_phy_rf6052_set_bandwidth()` updates `RF_CHNLBW`; `rtl92ce_phy_rf6052_set_cck_txpower()` and `rtl92ce_phy_rf6052_set_ofdm_txpower()` write BB TXAGC registers; helpers `rtl92c_phy_get_power_base()`, `_rtl92c_get_txpower_writeval_by_regulatory()`, and `_rtl92c_write_ofdm_power_reg()` combine EEPROM power limits, bandwidth, regulatory mode, dynamic-txpower state, and MCS offset tables.
- Dependencies: uses common PHY accessors, `rtl_phy` power-offset tables populated from table/PG data, `rtl_efuse` EEPROM-derived power arrays, and DM dynamic TX power state.
- Integration role: this is the chip RF backend invoked through common PHY code and cfg ops during init, channel change, and scan/link-power updates.
- Risks: heavy reliance on packed 4-byte power fields and magic register groupings; regulatory mode cases materially change the formula path; writes to undocumented addresses `0xc90/0xc98` piggyback on MCS power programming for specific RF types.
- Study notes: understand power programming by following data provenance: EEPROM read in `hw.c` -> PG offsets stored by `_rtl92c_store_pwrindex_diffrate_offset()` -> current channel/bw/regulatory adjustments here.
