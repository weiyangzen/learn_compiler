# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.h

Source group: `group-002878-f58b8a1b9863`
Grouped report: `Docs/researches/groups/group-002878-f58b8a1b9863_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/phy.h`
Purpose: local PHY header exporting the RTL8821AE/RTL8812AE PHY API plus local constants, layout structs, and small enums used by `phy.c`.

Important symbols/configuration:
- Power/index constants: `MAX_TX_COUNT`, `TX_1S..TX_4S`, `MAX_POWER_INDEX`, `MAX_DOZE_WAITING_TIMES_9x`.
- Calibration-related sizing macros: `IQK_*`, `APK_*`, `RF6052_MAX_PATH`, `TARGET_CHNL_NUM_2G_5G_8812`.
- Data layout structs: `efuse_contents`, `tx_power_struct`, antenna selection bitfields.
- Public entry points include config (`rtl8821ae_phy_mac_config`, `rtl8821ae_phy_bb_config`, `rtl8821ae_phy_rf_config`), runtime control (`rtl8821ae_phy_set_bw_mode`, `rtl8821ae_phy_sw_chnl`, `rtl8821ae_phy_set_rf_power_state`), calibration, and tx-power helpers.

Dependencies/integration:
- Declares interfaces used by the rest of the driver; relies on shared rtlwifi types like `struct ieee80211_hw`, `enum radio_path`, `enum io_type`, and `enum rf_pwrstate`.
- Keeps local chip-specific constants close to the implementation, especially efuse offsets and per-chip path/channel sizing.

Risks:
- `RT_CANNOT_IO(hw)` is defined as `false`, which disables the protective conditionals used throughout `phy.c`.
- `IQK_ADDA_REG_NUM` is defined twice; harmless if identical, but it is a maintenance smell.
- Several enum/struct members are only meaningful if external tables and rate/path constants match exactly; comments warn that `MAX_TX_COUNT` must stay `4`.

Study notes:
- This header is mostly a map of the invariants that `phy.c` assumes.
- The exported API makes the file boundary clear: init/config, tx power, calibration, channel/BW changes, and RF power transitions.
