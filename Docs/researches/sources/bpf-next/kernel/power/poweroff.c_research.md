# Research: sources/bpf-next/kernel/power/poweroff.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/poweroff.c`
- Purpose: registers SysRq `o` handling to power off the machine cleanly through the normal reboot API.
- Important symbols: `handle_poweroff()`, `poweroff_work`, `sysrq_poweroff_op`, `pm_sysrq_init()`.
- Dependencies: sysrq registration, workqueue scheduling, `kernel_power_off()`, and CPU mask helpers.
- Integration role: tiny operational hook that funnels emergency/manual poweroff into the PM/reboot stack instead of doing inline hard shutdown from the SysRq context.
- Risks and study notes: it always schedules work on the first online CPU, so behavior depends on boot CPU availability semantics; there is no extra policy gating here beyond SysRq enable masks.
