# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_pwrctrl.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_pwrctrl.h`
- Purpose/role: driver power-management state machine definitions for IPS/LPS/autosuspend/WoWLAN. It defines power-state bits, RF-off levels, deny reasons, `struct pwrctrl_priv`, and APIs for task-alive registration, CPWM/RPWM handling, IPS/LPS entry/exit, PS-mode setting, and wakeup/deny controls.
- Risks/study: this is heavily stateful and concurrency-sensitive; fields like `ps_deny`, `bips_processing`, `cpwm`/`rpwm`, and timers coordinate firmware and OS power transitions. Changes should be audited against command, xmit, and BT coexistence paths.
