# Research: sources/bpf-next/include/dt-bindings/memory/tegra124-mc.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/tegra124-mc.h`
Purpose: Tegra124 MC binding header with three namespaces: SWGROUP IDs, reset IDs, and detailed MC client IDs. It is used for memory-controller, SMMU/firewall, and reset integration. Risks/study notes: client IDs are sparse and generation-specific, and the shared `TEGRA_SWGROUP_*` names should not be assumed compatible with other Tegra families.
