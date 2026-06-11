# Research: sources/bpf-next/arch/x86/events/probe.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/probe.h`
- Purpose: declarations/macros supporting the MSR probe helper and simple PMU event-group construction.
- Important symbols/config: `struct perf_msr` fields are `msr`, `grp`, optional `test()`, `no_check`, and `mask`; `PMU_EVENT_GROUP()`/`__PMU_EVENT_GROUP()` build one-attribute sysfs groups around `attr_*`.
- Dependencies/integration: shared by `probe.c` and drivers such as `rapl.c`.
- Risks/study notes: `perf_msr_probe()` prototype names the boolean `no_zero` while the implementation uses `zero`; semantics are still clear from usage but worth checking when reading callers.
