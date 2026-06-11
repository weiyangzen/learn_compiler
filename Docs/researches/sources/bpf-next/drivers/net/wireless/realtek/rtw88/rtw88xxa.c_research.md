# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw88xxa.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw88xxa.c`
- Purpose: shared implementation for older 8821A/8811A/8812A-class USB-oriented chips, covering efuse parsing, power sequencing, RF/BB bring-up, channel/band switching, PHY stats, TX power, false-alarm accounting, IQK helpers, and thermal power tracking.
- Important symbols: exported entry points include `rtw88xxa_efuse_grant`, `rtw88xxa_read_efuse`, `power_on/off`, `phy_read_rf`, `set_channel`, `query_phy_status`, `set_tx_power_index`, `false_alarm_statistics`, IQK helpers, `phy_pwrtrack`, and `phy_cck_pd_set`. Key internal helpers are `rtw8812a_read_amplifier_type`, `rtw8812a_read_rfe_type`, `rtw88xxau_hw_reset`, LLT init, queue/page setup, band/RFE switching, and PHY BB/RF config.
- Dependencies: heavy use of register/mask macros from `reg.h`, common device state (`struct rtw_dev`, `rtw_hal`, `rtw_efuse`), PHY/BT coexistence/security/debug helpers, firmware download, HCI abstraction, and chip tables provided through `rtw_chip_info`.
- Integration role: this is the chip-family core used by transport-specific wrappers; it converts efuse bits and chip metadata into live MAC/BB/RF programming and runtime PHY maintenance.
- Risks: many hard-coded magic register values and path/band heuristics; behavior is sensitive to chip ID, cut version, HCI type, and efuse content. Some branches explicitly return `-EOPNOTSUPP` for non-USB efuse MAC extraction, so support matrix is intentionally partial.
- Study notes: track the call graph from `rtw88xxa_power_on()` first, then `rtw88xxa_set_channel()`, then `rtw88xxa_read_efuse()`. Those three explain most register programming and reveal how table-driven setup and runtime tuning interact.
