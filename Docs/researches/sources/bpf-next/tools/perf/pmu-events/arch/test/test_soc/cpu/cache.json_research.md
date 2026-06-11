# Research: sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/cache.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/test/test_soc/cpu/cache.json`
- Purpose and symbols: Minimal test file declaring a single event by reference with `ArchStdEvent: "L3_CACHE_RD"` instead of restating code/description fields.
- Dependencies and integration: It directly depends on `arch/test/arch-std-events.json` and validates that perf can import a standard event into a CPU-local JSON file.
- Risks and study notes: Because the event body is indirect, failures here would point to alias-resolution logic rather than PMU encoding logic. This is a good file to study when tracing standardized event reuse.
