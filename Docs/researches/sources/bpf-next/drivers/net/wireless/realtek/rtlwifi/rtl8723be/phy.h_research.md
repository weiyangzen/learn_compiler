# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.h

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/phy.h`
- Purpose: PHY constants, enums, and exported API declarations.
- Important symbols: TX-count/power limits, command-array sizes, IQK/LCK constants, table/config enums, and prototypes for PHY init/config/switch/calibration/power-state functions.
- Dependencies: shared rtlwifi enums (`radio_path`, `io_type`, `rf_pwrstate`, `nl80211_channel_type`).
- Integration role: the rest of the driver uses this header as the stable PHY control surface.
- Risks/study notes: many constants are hard-coded to chip-family assumptions (`MAX_TX_COUNT` comment explicitly warns changing it breaks EEPROM parsing).
