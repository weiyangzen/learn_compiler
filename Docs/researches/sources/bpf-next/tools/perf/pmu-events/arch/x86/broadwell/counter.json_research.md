# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/counter.json

Source group: `group-004465-d798b3b51185`
Grouped report: `Docs/researches/groups/group-004465-d798b3b51185_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/counter.json`
- Purpose: declares available fixed and generic counter counts per PMU unit for Broadwell-related units.
- Important symbols/configuration:
  - `core`: `CountersNumFixed=3`, `CountersNumGeneric=4`.
  - `CBOX`: `0` fixed, `2` generic.
  - `ARB`: `0` fixed, `2` generic.
  - `cbox_0`: `1` fixed, `0` generic.
- Integration role: this is capacity metadata for event scheduling/grouping rather than an event catalog; it constrains how many events can be collected simultaneously on each unit.
- Dependencies: higher-level event/metric scheduling must align event unit choice with these counts. This directly matters for metric constraints like grouped vs non-grouped collection.
- Risks:
  - Mixed numeric typing is visible: some counts are strings, one entry uses integer `1`. Any strict schema consumer needs normalization.
  - Unit naming mixes aggregate-style (`CBOX`) and instance-style (`cbox_0`) identifiers; matching logic must distinguish them correctly.
- Study notes: this file is small but operationally important. It explains why some metrics need multiplexing or no-group constraints even when formulas look simple.
