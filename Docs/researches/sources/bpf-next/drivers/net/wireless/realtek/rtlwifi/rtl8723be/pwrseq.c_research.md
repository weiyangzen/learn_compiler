# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.c

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.c`
- Purpose: instantiates power-sequence script arrays for the RTL8723B PCIe path.
- Important symbols: `rtl8723B_power_on_flow`, `rtl8723B_radio_off_flow`, `rtl8723B_card_disable_flow`, `rtl8723B_card_enable_flow`, `rtl8723B_suspend_flow`, `rtl8723B_resume_flow`, `rtl8723B_hwpdn_flow`, `rtl8723B_enter_lps_flow`, `rtl8723B_leave_lps_flow`.
- Dependencies: `struct wlan_pwr_cfg` plus the macro-expanded transition fragments from `pwrseq.h`/`pwrseqcmd.h`.
- Integration role: `hw.c` calls the generic power-sequence parser with these arrays during bring-up, suspend/resume, disable, and LPS transitions.
- Study notes: this file is pure data wiring; the actual semantics live in the macros and the parser implementation outside this prompt.
