# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/other.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/other.json`
- Purpose: miscellaneous Bonnell PMU events covering bus traffic, snoops, interrupts, EIST, thermal trips, and segment loads.
- Important symbols/configuration: large `BUS_*` family distinguishes `ALL_AGENTS` vs `SELF` via naming and `UMask`; also includes `EXT_SNOOP.*`, `CYCLES_INT_MASKED.*`, `EIST_TRANS`, `HW_INT_RCV`, `SEGMENT_REG_LOADS.ANY`, and `THERMAL_TRIP`.
- Dependencies: standard perf parsing; semantics are platform/bus-specific rather than architectural.
- Integration role: fills out non-core-execution observability for Bonnell, especially external bus behavior.
- Risks: these events are highly platform-specific and many counts are bus-cycle durations rather than discrete transactions; `ALL_AGENTS` and `SELF` variants should not be compared naively.
- Study notes: this is the least “pipeline-like” Bonnell file and the most board/platform-sensitive. It is best read as system-observability metadata.
