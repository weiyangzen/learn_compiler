# Research: sources/bpf-next/include/dt-bindings/memory/nvidia,tegra264.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/nvidia,tegra264.h`
Purpose: Tegra264 memory/SMMU binding constants. Important symbols are pre-shifted stream IDs via `TEGRA264_SID(x)` and a separate memory-client ID namespace for MC/SMMU users like PCIE, VI, VIC, UFS, HDA, MGBE, GPU, and APE. No includes. Risks/study notes: unlike older Tegra headers, SIDs are encoded as `(x << 8)`, so mixing raw byte SIDs from other generations would be a concrete bug.
