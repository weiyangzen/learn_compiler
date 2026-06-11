# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/ps.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/ps.h`
- Purpose: declares wl1251 power-save/ELP APIs.
- Important symbols/config: `wl1251_ps_set_mode()`, `wl1251_ps_elp_sleep()`, `wl1251_ps_elp_wakeup()`, `wl1251_elp_work()`.
- Dependencies/integration: includes `wl1251.h` and `acx.h`; imported anywhere the driver needs chip wake/sleep transitions.
- Risks/study notes: header itself is simple; the important study point is that nearly all runtime command paths depend on these functions for safe bus access.
