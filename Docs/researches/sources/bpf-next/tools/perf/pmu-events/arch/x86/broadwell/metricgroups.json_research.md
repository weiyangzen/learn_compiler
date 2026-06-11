# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/metricgroups.json

Source group: `group-004466-cb64872b90ae`
Grouped report: `Docs/researches/groups/group-004466-cb64872b90ae_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/metricgroups.json`
- Purpose: label-to-description map for metric groups used by Broadwell top-down and derived metric presentation.
- Important symbols/configuration: keys are group names only; values are short descriptions. There are broad functional groups (`Backend`, `Frontend`, `MemoryBound`, `Branches`), top-down level groups (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many issue/category groups such as `tma_memory_bound_group` or `tma_issueTLB`.
- Dependencies: this file depends on metric definitions elsewhere; it does not define formulas or membership. It is purely metadata for names already known to `perf`’s metric machinery.
- Integration role: provides user-facing grouping text so metrics can be organized in `perf` output and browsed by category instead of only as a flat list.
- Risks: there are multiple aliases for near-identical concepts (`MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`, `TopdownL*` and `tma_L*_group`), so downstream consumers must treat names consistently. Provenance strings indicate spreadsheet import rather than hand-curated semantics.
- Study notes: this file is useful for taxonomy, not behavior. When reading Broadwell metrics, use it to understand intended grouping boundaries, but look elsewhere for actual metric formulas.
