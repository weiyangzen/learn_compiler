# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-other.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-other.json`
- Purpose: defines a single package-scope uncore clock source.
- Important symbols/configuration: `UNC_CLOCK.SOCKET` on unit `CNCU`, `Counter: FIXED`, `EventCode: 0xff`, `PerPkg: 1`.
- Dependencies: requires a `CNCU` uncore PMU.
- Integration role: denominator/timebase for package-level uncore measurements.
- Risks: fixed uncore clocks are easy to misuse as if they were core cycles; scope is socket/package, not thread/core.
- Study notes: this is a supporting timing primitive for uncore metrics rather than a workload event.
