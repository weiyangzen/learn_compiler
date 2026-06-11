# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-cache.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-cache.json`
- Purpose: Arrow Lake uncore cache/home-agent cache-box TOR allocation events.
- Important symbols/configuration: only two `HAC_CBO` events, `UNC_HAC_CBO_TOR_ALLOCATION.ALL` and `.DRD`, both `PerPkg: 1`, counters `0,1`, event code `0x35`, distinguished by `UMask`.
- Dependencies: relies on an uncore PMU unit named `HAC_CBO`; package-scoped accounting is explicit via `PerPkg`.
- Integration role: gives perf minimal cache-box TOR visibility for package-level traffic allocation analysis.
- Risks: very small surface area; consumers may overgeneralize because only total allocations and coherent data reads are represented.
- Study notes: useful as a contrast with the much richer core PMU files; here the schema is the same, but semantics are package-wide uncore traffic, not per-core execution.
