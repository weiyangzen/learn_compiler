# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/metricgroups.json

Source group: `group-004526-2dcf61098a31`
Grouped report: `Docs/researches/groups/group-004526-2dcf61098a31_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/metricgroups.json`
Purpose: name-to-description map for metric group labels used by Skylake-X `perf` metrics, especially Intel top-down analysis categories and issue-focused groupings.

- Important symbols/configuration:
  - Keys are group identifiers such as `TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`, and many semantic buckets like `Frontend`, `MemoryBound`, `DSB`, `MachineClears`, `Prefetches`, `MemOffcore`.
  - Most values are short provenance strings, often “Grouping from Top-down Microarchitecture Analysis Metrics spreadsheet.”
  - `tma_issue*` keys document issue-centric metric relationships rather than direct PMU events.
- Dependencies:
  - This file does not define metrics or events itself; it depends on external metric definitions using these group names consistently.
  - Naming conventions visibly mirror Intel TMA terminology (`tma_*`, `TopdownL*`).
- Integration role:
  - Acts as metadata for organizing or presenting derived metrics in `perf`, likely for filtering, display grouping, or documentation rather than hardware programming.
  - Bridges raw event definitions and higher-level analysis categories.
- Risks:
  - Pure string metadata means no hardware breakage, but name drift would fragment grouping behavior across tooling if metric definitions reference mismatched keys.
  - Duplicate conceptual groups exist in different naming styles (`MemoryBW` and `Memory_BW`, `MachineClears` and `Machine_Clears`), which suggests compatibility burden.
- Study notes:
  - Treat this as a controlled vocabulary, not executable logic.
  - The presence of both `TopdownL*` and `tma_L*_group` suggests multiple naming eras or consumers that must be kept in sync.
