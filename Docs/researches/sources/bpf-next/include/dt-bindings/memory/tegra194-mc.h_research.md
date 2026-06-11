# Research: sources/bpf-next/include/dt-bindings/memory/tegra194-mc.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/tegra194-mc.h`
Purpose: Tegra194 extension of the Tegra186 model, with more SIDs for RCE/VI/ISP falcons, NVDLA, PVA, extra PCIe roots, NVDEC/NVENC instances, and a much larger client-ID table. Integration is the same MC/SMMU/firewall space. Risks/study notes: the header is a superset, not a drop-in alias; similar names can point to different availability/semantics across Tegra186 vs Tegra194.
