# Research: sources/bpf-next/kernel/trace/rv/Kconfig

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/rv/Kconfig`
- Purpose: Kconfig entry point for runtime verification (RV) infrastructure and monitor/reactor selection.
- Important configuration: `menuconfig RV` enables the subsystem and selects `TRACING`; `RV_PER_TASK_MONITORS` bounds simultaneous per-task monitors from 1 to 8, default 2.
- Event/monitor plumbing: several hidden bool symbols (`RV_MON_EVENTS`, `RV_MON_MAINTENANCE_EVENTS`, `DA_MON_EVENTS_*`, `LTL_MON_EVENTS_ID`, `RV_LTL_MONITOR`, `RV_HA_MONITOR`, etc.) appear to control generated monitor/event families and dependency propagation.
- Integration role: sources a large set of monitor sub-Kconfigs grouped by domain (`sched`, `rtapp`, `deadline`, etc.), then exposes reactor options.
- Reactor configuration: `RV_REACTORS` defaults on under `RV`; `RV_REACT_PRINTK` and `RV_REACT_PANIC` also default on and describe exception-handling behavior.
- Risks/study notes: monitor discovery is decentralized via many `source` lines; adding a monitor requires wiring both Kconfig and Makefile. The help text points to runtime-verification documentation as the canonical behavioral reference.
