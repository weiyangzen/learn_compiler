# Research: sources/bpf-next/drivers/clocksource/hyperv_timer.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/hyperv_timer.c`
- Purpose/integration: Hyper-V synthetic timer and clocksource driver, with two clocksource backends (`HV_MSR_TIME_REF_COUNT` and TSC reference page) plus per-CPU clockevents using stimer0 in either Direct Mode or legacy VMbus-message mode.
- Key points/risks/study notes: core symbols are `hv_clock_event`, `direct_mode_enabled`, `hv_stimer_alloc()/cleanup()`, `hyperv_cs_tsc`, `hyperv_cs_msr`, and `hv_sched_clock_offset`. The main study topic is the split initialization model: old Hyper-V versions defer timer bring-up until VMbus is ready, while newer versions can register normal per-CPU IRQ-backed clockevents early.
