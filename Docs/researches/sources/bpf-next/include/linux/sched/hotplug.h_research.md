# Research: sources/bpf-next/include/linux/sched/hotplug.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/hotplug.h`
Purpose: scheduler CPU-hotplug lifecycle interface. It declares hooks for start, activate, deactivate, and optionally drain/die stages.
Key symbols: `sched_cpu_starting()`, `sched_cpu_activate()`, `sched_cpu_deactivate()`, optional `sched_cpu_wait_empty()` and `sched_cpu_dying()`, plus `idle_task_exit()`.
Integration / risks / study notes: functions become `NULL` macros or no-ops when hotplug is absent, so callback registrants must tolerate missing stages. The header is orchestration-only; hotplug state transitions are implemented elsewhere.
