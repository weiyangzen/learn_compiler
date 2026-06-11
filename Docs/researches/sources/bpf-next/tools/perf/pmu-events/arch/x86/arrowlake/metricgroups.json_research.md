# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/metricgroups.json

Source group: `group-004463-d427dd83c955`
Grouped report: `Docs/researches/groups/group-004463-d427dd83c955_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/metricgroups.json`
Provides a flat JSON object mapping metric-group names to short descriptions. Unlike the other files, it contains no PMU encodings; it is grouping metadata.

Important contents are the large families of group keys: high-level user buckets (`Frontend`, `Backend`, `Compute`, `MemoryBound`, `Flops`), topdown level groups (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many issue/category-specific `tma_*_group` names. The values are mostly boilerplate strings pointing back to the top-down spreadsheet, with a few explicit descriptions for topdown levels and issue-group relationships.

Integration role: this likely labels or organizes metric formulas defined elsewhere in the Arrow Lake perf event set. It is glue metadata for grouping metrics in reports/UI rather than for programming PMU hardware.

Risk is mostly maintainability: the file is highly redundant, carries multiple naming conventions for similar concepts (`TopdownL*` and `tma_L*_group`, `MachineClears` and `Machine_Clears`), and offers little semantic detail beyond external spreadsheet references. Study notes: treat it as a vocabulary registry; the meaningful structure is in the keys, not the repeated descriptions.
