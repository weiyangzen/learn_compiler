# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/metricgroups.json

Source group: `group-004509-dd62731429f6`
Grouped report: `Docs/researches/groups/group-004509-dd62731429f6_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/metricgroups.json`
**Purpose:** Flat metadata map from metric-group names to human-readable descriptions for Meteor Lake `perf` metrics. It defines grouping taxonomy, not PMU programming.

**Important symbols/configuration:** Keys are the substance here. The file mixes broad product-style buckets (`Frontend`, `Backend`, `MemoryBound`, `CacheMisses`), topdown levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), detailed TMA contribution groups (`tma_frontend_bound_group`, `tma_l3_bound_group`, `tma_machine_clears_group`, etc.), and issue tags (`tma_issueBM`, `tma_issueFB`, `tma_issueTLB`, ...). Most values are placeholder provenance strings pointing back to a “Top-down Microarchitecture Analysis Metrics spreadsheet”; only a subset give precise semantics such as “Metrics for top-down breakdown at level N”.

**Dependencies/integration role:** This is a naming/organization layer consumed by metric definitions and reporting code so metrics can be filtered, grouped, or surfaced under stable category labels. The keys behave like an external interface: metrics elsewhere can attach themselves to these group IDs.

**Risks:** There is visible duplication and inconsistent naming style (`MachineClears` vs `Machine_Clears`, `MemoryBW` vs `Memory_BW`, `Ret` vs `Retire`, `TopdownL1` vs `tma_L1_group`). That suggests compatibility pressure: removing or renaming keys could break metric references or user workflows even if the descriptions are redundant. Because most values are generic placeholders, meaning is effectively carried by the key string alone.

**Study notes:** Treat this file as taxonomy, not documentation. The useful signal is the set of supported group identifiers and their aliasing patterns, especially the coexistence of legacy-looking names and `tma_*` names for the same conceptual topdown hierarchy.
