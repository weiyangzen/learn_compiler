# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/virtual-memory.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/virtual-memory.json`
- Purpose: core PMU event catalog for Sapphire Rapids TLB/page-walk behavior, focused on DTLB/ITLB misses and page-walk outcomes.
- Important symbols/configuration: three event-code groups dominate: `0x12` for `DTLB_LOAD_MISSES.*`, `0x13` for `DTLB_STORE_MISSES.*`, and `0x11` for `ITLB_MISSES.*`. `CounterMask: "1"` appears on `*_WALK_ACTIVE`, while `SampleAfterValue` is pre-populated for sampling defaults.
- Visible semantics: each family distinguishes STLB hits, walk-active cycles, walk-completed totals, page-size-specific completions (`4K`, `2M_4M`, `1G` where present), and walk-pending occupancy-style counts.
- Dependencies/integration role: standard perf architectural event JSON; no `Unit` means core PMU events rather than named uncore PMUs. These definitions support perf’s virtual-memory and page-walk reporting on Sapphire Rapids.
- Risks: `WALK_ACTIVE` and `WALK_PENDING` reuse the same `UMask` within each family, so the distinction depends on counter-mask/measurement semantics rather than different encodings. Consumers must understand occupancy-vs-threshold style events to avoid misreading counts as plain occurrences.
- Study notes: the file is intentionally regular. Compare load/store/itlb families side by side; the main asymmetry is that ITLB lacks a `1G` explicit completion event in this excerpt.
