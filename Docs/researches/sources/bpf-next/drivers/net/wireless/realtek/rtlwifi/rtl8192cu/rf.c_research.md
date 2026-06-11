# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/rf.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/rf.c`
- Purpose: CU RF6052 programming for bandwidth and transmit power, plus RF table loading.
- Important symbols: `rtl92cu_phy_rf6052_set_bandwidth()`, `rtl92cu_phy_rf6052_set_cck_txpower()`, `rtl92c_phy_get_power_base()`, `_rtl92c_get_txpower_writeval_by_regulatory()`, `_rtl92c_write_ofdm_power_reg()`, `rtl92cu_phy_rf6052_set_ofdm_txpower()`, and `rtl92cu_phy_rf6052_config()`.
- Dependencies: shared rtlwifi PHY state, EFUSE power tables, DM dynamic-power level, and table-loaded RF register arrays.
- Integration role: converts EEPROM/regulatory/channel/bandwidth/dynamic-TX-power state into concrete BB/RF TX gain registers.
- Risks: dense power arithmetic with many policy branches (`eeprom_regulatory` 0..3); values are saturated bytewise after composition, which is correct-looking but easy to break; high-power overrides in DM layer can bypass normal regulatory math.
- Study notes: this file is the main consumer of EEPROM power arrays built in `hw.c` and PG tables stored in `rtl_phy->mcs_offset`.
