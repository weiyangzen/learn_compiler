# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pwrseqcmd.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/pwrseqcmd.h`
- Purpose: compact DSL definition for hardware power-sequence command tables.
- Important symbols/configuration: command enums `PWR_CMD_*`; base-address and interface/fab/cut masks; `enum pwrseq_delay_unit`; packed `struct wlan_pwr_cfg`; field-extraction macros `GET_PWR_CFG_*`; parser declaration `rtl_hal_pwrseqcmdparsing()`.
- Dependencies: `wifi.h` for shared types and `struct rtl_priv`.
- Integration role: shared ABI between chip-specific power-sequence tables and the generic interpreter in `core.c`.
- Risks: bitfield-heavy layout plus mask matching makes correctness table-driven and hard to validate by inspection.
- Study notes: the header is only half the story; `rtl_hal_pwrseqcmdparsing()` shows how these table entries are executed.
