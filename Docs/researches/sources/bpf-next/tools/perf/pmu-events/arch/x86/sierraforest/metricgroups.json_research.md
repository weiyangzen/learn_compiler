# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/metricgroups.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/metricgroups.json`
- Purpose: metric-group name registry for Sierra Forest metrics/topdown organization.
- Important symbols/configuration: it maps group identifiers to short descriptions, including user-facing groups like `Flops`, `Ifetch`, `Power`, `Summary`, plus topdown hierarchy groups (`TopdownL1/L2/L3`, `tma_*` groups).
- Dependencies/integration role: this is not an event list; it is metadata that organizes metrics elsewhere into named groupings in perf’s presentation layer.
- Risks: it defines only names/descriptions, not formulas or membership. Any consumer that expects this file alone to reconstruct metric composition will be incomplete.
- Study notes: the coexistence of legacy-style names (`TopdownL1`) and `tma_*` names suggests compatibility/support for multiple naming conventions over the same analysis taxonomy.
