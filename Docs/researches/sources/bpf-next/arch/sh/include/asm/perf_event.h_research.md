# Research: sources/bpf-next/arch/sh/include/asm/perf_event.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/perf_event.h`
- Purpose/key symbols: SH PMU descriptor (`sh_pmu`) and registration hooks. Captures event enable/disable/read, raw event mask, cache-event mapping, and maximum event count.
- Dependencies/integration/risks: Integrates with arch perf code and hardware PMC reservation. Risk is small `MAX_HWEVENTS` and backend-specific `event_map()`/cache table correctness.
