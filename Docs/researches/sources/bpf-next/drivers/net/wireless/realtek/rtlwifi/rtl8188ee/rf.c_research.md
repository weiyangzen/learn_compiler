# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.c

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.c`
- Purpose: RTL8188EE RF6052 control path for bandwidth switching, CCK/OFDM transmit power programming, and RF-path initialization from headerfile-backed tables.
- Important symbols: `rtl88e_phy_rf6052_set_bandwidth`, `rtl88e_phy_rf6052_set_cck_txpower`, `rtl88e_phy_rf6052_set_ofdm_txpower`, `rtl88e_phy_rf6052_config`, plus helpers that derive power bases and regulatory write values from `rtl_phy` and `rtl_efuse`.
- Dependencies/integration: uses `rtl_set_rfreg`, `rtl_set_bbreg`, `rtl_get_bbreg`, `rtl88e_dm_txpower_track_adjust`, `rtl88e_phy_config_rf_with_headerfile`, and `rtl_priv` substructures. It bridges EEPROM/regulatory state into concrete RF/BB registers during init and channel/power changes.
- Risks/study notes: logic is heavily table/magic-number driven and branches on `eeprom_regulatory`. Power writes are clamped late, not at source. The path-B CCK offset assembly is asymmetric (`<< 24` on byte 15) and worth double-checking. Only paths A/B are materially handled.
