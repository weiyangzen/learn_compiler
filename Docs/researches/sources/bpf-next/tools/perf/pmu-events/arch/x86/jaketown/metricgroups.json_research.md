# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/metricgroups.json

Source group: `group-004503-a6fbb08cbac4`
Grouped report: `Docs/researches/groups/group-004503-a6fbb08cbac4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/metricgroups.json`
- Purpose: provides human-readable descriptions for metric-group names used in Jaketown perf metrics, especially top-down analysis groupings.
- Important symbols/configuration: keys are group identifiers, values are short descriptions. The file includes broad topical tags (`Backend`, `Frontend`, `MemoryBound`), top-down level groups (`TopdownL1`-`TopdownL6`, `tma_L1_group`-`tma_L6_group`), issue buckets (`tma_issue*`), and many `tma_*_group` category names.
- Dependencies: it is metadata for metric definitions elsewhere; this file does not define formulas or events by itself. Consumers must already know these group names from metrics or UI code.
- Integration role: enables grouping and labeling of metrics in perf output, especially for top-down microarchitecture analysis and issue-oriented drill-down.
- Risks: naming duplication and casing variation are visible (`MachineClears` vs `Machine_Clears`, `TopdownL*` vs `tma_L*_group`), so tooling must treat names literally. If metrics reference a near-match instead of an exact key, grouping will fail silently.
- Study notes: this file is best read as a vocabulary table, not behavior. The strongest structure is the split between legacy/topical group names and the newer `tma_*` taxonomy.
