# Research: sources/bpf-next/drivers/macintosh/windfarm_pm91.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_pm91.c`
- Purpose: SMU-based single-CPU desktop G5 (`PowerMac9,1`) controller with separate CPU, drive-bay, and slots fan loops.
- Key symbols: `wf_smu_create_cpu_fans()`, `wf_smu_create_drive_fans()`, `wf_smu_create_slots_fans()`, plus their `*_tick()` functions. CPU output is mirrored across up to three CPU fans.
- Dependencies/integration: relies on SMU sensors/controls and the generic PID helpers; binds to the Windfarm core via notifier events.
- Risks: same documented unload race pattern as `pm81`, including delayed teardown and manual `wf_put_*()` cleanup. Drive/slots PID behavior changes with control type because `param.additive` depends on `WF_CONTROL_RPM_FAN` vs PWM. Overtemp criteria for slots power are intentionally left disabled.
