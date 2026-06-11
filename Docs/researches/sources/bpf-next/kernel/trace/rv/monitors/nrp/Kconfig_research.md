# Research: sources/bpf-next/kernel/trace/rv/monitors/nrp/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/nrp/Kconfig`
Purpose/integration: enables the `nrp` scheduler monitor, which checks that preemption requires `need_resched`.  
Symbols/config/deps: depends on `RV` and `RV_MON_SCHED`; defaults `y` except on `ARM64`; selects `DA_MON_EVENTS_ID` for per-task deterministic-automaton tracing with IDs.  
Risks/study notes: the help text explicitly calls it unstable on arm64, so architecture behavior is part of the monitor’s known risk profile.
