# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/counter.json

Source group: `group-004532-0a21c2eb16fb`
Grouped report: `Docs/researches/groups/group-004532-0a21c2eb16fb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/counter.json`

- Purpose: declares the Westmere EP/DP core PMU counter inventory.
- Important symbols/configuration:
  - `Unit: "core"`.
  - `CountersNumFixed: "4"`.
  - `CountersNumGeneric: "4"`.
- Dependencies/integration:
  - This is scheduling/capacity metadata for perf; it explains why many Westmere events in `cache.json` target counters `0..3` and why fixed-counter assumptions can exist elsewhere.
- Risks:
  - Counter pressure is high on this microarchitecture: only four generic counters means many multi-event analyses will multiplex.
  - Any mismatch between this metadata and event files would distort grouping/schedulability decisions.
- Study notes:
  - Small file, but it is the hardware-capability context needed to interpret the rest of the Westmere PMU catalog.
