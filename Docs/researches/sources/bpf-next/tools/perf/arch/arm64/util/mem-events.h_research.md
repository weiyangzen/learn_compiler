# Research: sources/bpf-next/tools/perf/arch/arm64/util/mem-events.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/mem-events.h`
- Purpose: declaration of arm64 memory-event template table.
- Important symbols: `extern struct perf_mem_event perf_mem_events_arm[...]`.
- Dependencies: common perf memory-event type.
- Integration role: shared declaration for PMU init and other users.
- Risks/study notes: none beyond keeping array size aligned with enum.
