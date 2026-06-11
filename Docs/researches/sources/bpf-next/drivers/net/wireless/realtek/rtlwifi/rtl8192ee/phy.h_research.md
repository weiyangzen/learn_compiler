# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/phy.h

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/phy.h`
- Purpose: constants, enums, small command structs, and exported PHY/RF function prototypes for the 8192EE implementation.
- Important symbols: `MAX_TX_COUNT` comment is important because EEPROM parsing depends on it staying `4`; `struct swchnlcmd` and `enum swchnlcmd_id` define the mini command language used for staged channel switching; `enum baseband_config_type` and `enum ant_div_type` label configuration/capability modes.
- Dependencies: consumes shared rtlwifi enums such as `enum radio_path`, `enum io_type`, `enum rf_pwrstate`, and mac80211 channel types.
- Integration role: defines the public contract between `phy.c`, `rf.c`, and callers in `hw.c`/DM code.
- Risks: several constants are protocol-critical but lightly documented; `RT_CANNOT_IO(hw)` being a macro literal `false` effectively disables I/O refusal logic across the PHY code.
- Study notes: this header is the map for the large `phy.c` file; the command IDs and calibration-related constants explain a lot of the control flow there.
