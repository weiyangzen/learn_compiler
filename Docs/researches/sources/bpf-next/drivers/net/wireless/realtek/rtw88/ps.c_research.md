# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/ps.c

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/ps.c`
- Purpose: idle/leisure power-save implementation, coordinating IPS, LPS, deep LPS, firmware acknowledgements, and coexistence notifications.
- Key symbols:
  - `rtw_enter_ips()` and `rtw_leave_ips()` manage full idle power transitions around `rtw_core_stop()` / `rtw_core_start()` and HCI link power save toggling.
  - `rtw_power_mode_change()` is the low-level RPWM/CPWM handshake for deep power mode requests; it toggles request bits, optionally adds `POWER_TX_WAKE`, polls for firmware acknowledgement, and dumps firmware debug info on timeout.
  - `rtw_enter_lps()` / `rtw_leave_lps()` wrap `__rtw_enter_lps*` and `__rtw_leave_lps*`, updating `lps_conf`, firmware power mode, HCI link/deep PS state, and coexistence state.
  - `rtw_fw_leave_lps_check_*()` has two sync strategies: wait for a C2H completion if firmware advertises `FW_FEATURE_LPS_C2H`, otherwise poll `REG_TCR` until firmware restores it.
  - `rtw_recalc_lps()` recomputes whether power save is allowed based on the set of VIFs and only enables PS for exactly one station VIF with `cfg.ps`.
- Dependencies/integration: called from watchdog, scan paths, and start/stop flows in `main.c`; depends on HCI deep/link PS callbacks, firmware power-mode commands, coexistence notifications, and register access.
- Risks:
  - Power-save entry/exit relies on tight ordering between firmware commands and HCI-level PS toggles; reordering can send frames with stale PS bits or wedge the device in deep sleep.
  - `rtw_leave_ips()` only restores port registers by iterating VIFs after power-up; any runtime state not encoded in `rtw_vif_port_config()` must be restored elsewhere.
  - `rtw_recalc_lps()` treats any non-station VIF as a hard disqualifier; multi-role changes can unexpectedly force LPS off.
- Study notes: start with `rtw_enter_lps()` and `rtw_power_mode_change()` to understand the split between firmware LPS state and bus-level low-power state. Then read `rtw_recalc_lps()` to see when the core allows those transitions.
