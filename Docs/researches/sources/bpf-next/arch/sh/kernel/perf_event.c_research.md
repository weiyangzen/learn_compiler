# Research: sources/bpf-next/arch/sh/kernel/perf_event.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/perf_event.c`
- Purpose: generic SH PMU framework for hardware counters; allocates per-CPU event slots, reserves/releases PMC hardware, maps generic perf event types to backend encodings, and drives start/stop/read hooks.
- Integration: backends register via `register_sh_pmu()`, supplying `event_map`, cache-event tables, read/enable/disable methods, and event count. Risk/study: PMU is marked `PERF_PMU_CAP_NO_INTERRUPT`, so this only supports counting, not interrupt-driven sampling.
