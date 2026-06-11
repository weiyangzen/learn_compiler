# Research: sources/bpf-next/include/soc/tegra/mc.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/mc.h`
This is the main Tegra memory-controller/SMMU/interconnect description header. Important data models include `struct tegra_mc_client`, `struct tegra_smmu_soc`, reset and ICC ops tables, SoC register layouts (`struct tegra_mc_regs`, `struct tegra_mc_soc`), and the runtime controller object `struct tegra_mc`; public helpers include SMMU probe/remove, ICC translation, EMEM configuration, device lookup/probing, and carveout queries. Dependencies are broad: clocks, IRQ, reset, interconnect, Tegra ICC, and `struct tegra_bpmp *` embedded in `tegra_mc`, so this header sits at the intersection of MC, SMMU, bandwidth management, and BPMP-backed memory-frequency control. Main risks are configuration complexity and SoC-specific behavior packed into data tables, plus the split semantics of client IDs/SIDs/SWGROUPs across generations; study it as a descriptor schema first, then map which fields are consumed by MC core code versus SMMU versus ICC.
