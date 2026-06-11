# Research: sources/bpf-next/include/dt-bindings/memory/tegra186-mc.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/tegra186-mc.h`
Purpose: Tegra186 MC/SMMU binding constants. It defines special/pass-through SIDs, many engine SIDs, host1x virtualization/context/VM SIDs, SE VM SIDs, and a large memory-client ID table. No includes. Risks/study notes: SID and memory-client namespaces are separate, virtualization-specific IDs are prominent here, and raw SID values differ in shape from newer Tegra264’s shifted encoding.
