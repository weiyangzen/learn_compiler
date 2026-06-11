# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/phy_common.h`
- Purpose: shared declarations/constants for the RTL8192C PHY common layer.
- Important symbols/configuration: command-table sizes (`MAX_PRECMD_CNT`, `MAX_RFDEPENDCMD_CNT`, `MAX_POSTCMD_CNT`), calibration limits (`IQK_*`, `MAX_TOLERANCE`, `MAX_TXPWR_IDX_NMODE_92S`), EEPROM content offsets (`CT_OFFSET_*`), `enum swchnlcmd_id`, `struct swchnlcmd`, `enum baseband_config_type`, `struct tx_power_struct`, and exported PHY function prototypes.
- Dependencies: types from mac80211/kernel and driver-wide enums like `enum radio_path`, `enum rf_pwrstate`, `enum io_type`, `enum wireless_mode`.
- Integration role: establishes the common API contract used by rtl8192ce `phy.c`, `rf.c`, `hw.c`, and potentially sibling 8192c-family drivers.
- Risks: contains misspelled prototype names such as `rtl92c_phy_config_rf_with_feaderfile`; duplicates many constants later repeated in `rtl8192ce/phy.h`; `RT_CANNOT_IO(hw)` hardcodes `false`, masking error-path behavior in this subset.
- Study notes: compare with `rtl8192ce/phy.h` to see which pieces are intended shared-vs-chip-local and where declarations diverged over time.
