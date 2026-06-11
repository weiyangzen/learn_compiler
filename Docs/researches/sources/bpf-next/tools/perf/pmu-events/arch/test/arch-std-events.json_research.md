# Research: sources/bpf-next/tools/perf/pmu-events/arch/test/arch-std-events.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/test/arch-std-events.json`
- Purpose and symbols: Test-only standard-architecture event definition containing one shared symbol, `L3_CACHE_RD`, with `EventCode` `0x40`.
- Dependencies and integration: `arch/test/test_soc/cpu/cache.json` consumes this through `ArchStdEvent`, so this file acts as a reusable registry entry for indirection testing.
- Risks and study notes: The file is intentionally tiny; its main value is validating that standard event aliases resolve correctly rather than exercising complex PMU metadata.
