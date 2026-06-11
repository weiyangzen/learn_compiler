# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/counter.json

Source group: `group-004492-c1d94bd4eda4`
Grouped report: `Docs/researches/groups/group-004492-c1d94bd4eda4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/counter.json`
- Purpose: counter-topology metadata for Ice Lake PMU units rather than event definitions.
- Important symbols/config: three unit entries are present: `core` with `CountersNumFixed=4` and `CountersNumGeneric=8`, `ARB` with `2` generic counters, and `CLOCK` with `1` fixed counter.
- Dependencies/integration: likely consumed alongside per-unit event tables to describe scheduling capacity and legal counter placement.
- Risks: numeric values are inconsistently typed (`"4"` as strings in most places, bare `1` for `CLOCK.CountersNumFixed`), so parsers must tolerate mixed JSON number/string encodings. The file is tiny but schema-sensitive.
- Study notes: this file is the hardware-capacity companion to event JSONs; it matters when reasoning about multiplexing pressure and whether an event family can fit on fixed vs generic counters.
