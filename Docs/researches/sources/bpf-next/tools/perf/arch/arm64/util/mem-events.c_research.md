# Research: sources/bpf-next/tools/perf/arch/arm64/util/mem-events.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/mem-events.c`
- Purpose: arm64 perf memory-event templates backed by SPE auxtrace.
- Important symbols: `perf_mem_events_arm[]` with load/store/load+store format strings.
- Dependencies: common perf memory-event structures.
- Integration role: lets generic perf mem mode synthesize ARM SPE event strings with `ts_enable`, `pa_enable`, filters, and optional latency.
- Risks/study notes: templates hardcode SPE-specific syntax and assume PMU name substitution by caller.
