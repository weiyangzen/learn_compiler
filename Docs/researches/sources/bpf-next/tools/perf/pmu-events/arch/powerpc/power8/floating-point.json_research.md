# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/floating-point.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/floating-point.json`
- Purpose: tiny POWER8 catalog exposing only two FXU occupancy states despite the floating-point filename.
- Important symbols/config: `PM_FXU_BUSY` and `PM_FXU_IDLE`.
- Dependencies: standalone raw counters; no visible derived formulas in this prompt depend on them.
- Integration role: likely a narrow supplement for utilization studies where FXU saturation or idleness matters.
- Risks: file/category naming is misleading because the visible events are fixed-point execution-unit state, not floating-point operations.
- Study notes: because the file is so small, its main value is documenting that POWER8’s event catalogs are partitioned by topic only loosely, not strictly.
