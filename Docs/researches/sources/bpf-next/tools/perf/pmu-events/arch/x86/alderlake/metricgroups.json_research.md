# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/metricgroups.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/metricgroups.json`
- Purpose: string-to-description map for metric group names used in the Alder Lake PMU metrics hierarchy.
- Important symbols/configuration: keys include broad user-facing groups (`Backend`, `Frontend`, `MemoryBound`, `Flops`), top-down hierarchy levels (`TopdownL1`..`TopdownL6`, `tma_L1_group`..`tma_L6_group`), and many fine-grained `tma_*_group` categories.
- Dependencies: no event encodings here; it depends entirely on external metric definitions using these names consistently.
- Integration role: this is metadata for grouping and labeling metrics, not for programming counters. It likely drives presentation, filtering, or grouping in perf metric output.
- Risks: naming is intentionally redundant and mixed-case (`MemoryBW` and `Memory_BW`, `MachineClears` and `Machine_Clears`, `TopdownL*` and `tma_L*_group`). Consumers should treat keys literally and avoid normalization that could collapse distinct names.
- Study notes: the file documents taxonomy more than behavior. The most meaningful split is between generic umbrella labels and the `tma_*` family, which encodes the top-down microarchitecture analysis structure and issue-oriented subgroups.
