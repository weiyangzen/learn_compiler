# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.c

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.c`
- Purpose: RTL8723BE RF6052 control logic for bandwidth switching, CCK/OFDM transmit-power programming, regulatory power shaping, and RF path initialization from parameter tables/header files.
- Important symbols/config: `rtl8723be_phy_rf6052_set_bandwidth`, `rtl8723be_phy_rf6052_set_cck_txpower`, `rtl8723be_phy_rf6052_set_ofdm_txpower`, `_rtl8723be_get_txpower_writeval_by_regulatory`, `_rtl8723be_write_ofdm_power_reg`, `rtl8723be_phy_rf6052_config`. It relies on `RF6052_MAX_TX_PWR`, `rtlphy->mcs_txpwrlevel_origoffset`, EFUSE regulatory mode, and dynamic-TX-power state from `dm`.
- Dependencies/integration: uses common register accessors (`rtl_set_bbreg`, `rtl_set_rfreg`, `rtl_get_bbreg`) and RF definitions from `reg.h`; integrates with DM power tracking via `rtl8723be_dm_txpower_track_adjust`; final RF programming depends on headerfile/table-based config via `rtl8723be_phy_config_rf_with_headerfile`.
- Risks/study notes: power values are byte-packed arithmetic on `u32`s, so saturation behavior is subtle. OFDM writes are clamped after final composition, but CCK tracking adjustment occurs after initial clamping and is written without a second explicit saturation pass. The code also only actively configures RF paths A/B; C/D cases are stubbed out.
