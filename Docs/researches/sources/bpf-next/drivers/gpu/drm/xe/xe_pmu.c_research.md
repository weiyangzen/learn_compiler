# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pmu.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pmu.c`
- Purpose: registers a perf PMU exposing GT residency/frequency and engine-activity counters.
- Important symbols: config bit masks, event IDs, `xe_pmu_event_init/read/start/stop`, sysfs event/format attribute groups, `set_supported_events()`, `xe_pmu_register()`.
- Dependencies/integration: depends on GT lookup, HW engine lookup, GuC engine activity, GuC PC frequency queries, forcewake, runtime PM, perf core, and SR-IOV PF function IDs.
- Risks/study notes: events are device-wide but parameterized by GT/engine/function. Forcewake refs are stored per event in `pmu_private` and released in destroy. Frequency events are instantaneous values, so accumulation logic differs from monotonic counters.
