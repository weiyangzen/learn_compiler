# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/pwrseq.c`
Purpose: concrete power-sequence tables for RTL8723A/8723E state transitions.

Important symbols/configuration:
- Defines `struct wlan_pwr_cfg` arrays:
  - `rtl8723A_power_on_flow`
  - `rtl8723A_radio_off_flow`
  - `rtl8723A_card_disable_flow`
  - `rtl8723A_card_enable_flow`
  - `rtl8723A_suspend_flow`
  - `rtl8723A_resume_flow`
  - `rtl8723A_hwpdn_flow`
  - `rtl8723A_enter_lps_flow`
  - `rtl8723A_leave_lps_flow`

Dependencies:
- Macros from `pwrseq.h` and generic parser logic from `../pwrseqcmd.h`.

Integration role:
- `hw.c` invokes `rtl_hal_pwrseqcmdparsing(..., RTL8723_NIC_*_FLOW)` to execute these declarative sequences.

Risks:
- Pure data, but correctness depends entirely on parser semantics and exact step ordering.
- Naming uses `8723A` while driver is `8723ae`; the silicon family is shared but that naming can obscure scope.

Study notes:
- Read alongside `pwrseq.h` macro expansions; this file mostly instantiates those macro-defined scripts.
