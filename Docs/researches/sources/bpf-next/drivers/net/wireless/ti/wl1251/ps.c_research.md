# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/ps.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/ps.c`
- Purpose: manages wl1251 power-save modes and ELP entry/exit.
- Important symbols/config: `wl1251_ps_elp_sleep()` schedules delayed ELP entry, `wl1251_ps_elp_wakeup()` polls `HW_ACCESS_ELP_CTRL_REG_ADDR` until `ELPCTRL_WLAN_READY`, and `wl1251_ps_set_mode()` sequences firmware ACX/CMD state for active, power-save, and idle modes.
- Dependencies/integration: depends on ELP register definitions from `reg.h`, low-level IO helpers, and ACX/CMD power-save primitives. Called from config, IRQ, TX, scan, and stop/start paths.
- Risks/study notes: wakeup uses polling instead of interrupt completion, noted as a temporary simplification. Mode transitions are multi-step and not transactional; partial failures may leave firmware state different from `wl->station_mode`.
