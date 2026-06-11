# Research: sources/bpf-next/drivers/memory/tegra/tegra234.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra234.c`
- Purpose: Tegra234 MC SoC description plus ICC-to-BPMP bandwidth manager glue.
- Important symbols: `tegra234_mc_clients[]` maps MC client IDs to names, SIDs, BPMP interconnect IDs, traffic types, and SID override/security registers; `tegra234_mc_icc_set()` packages bandwidth requests into `MRQ_BWMGR_INT`; `tegra234_mc_icc_aggregate()` adjusts aggregate peak bandwidth for CPU clusters; `tegra234_mc_soc` exports the SoC descriptor.
- Dependencies: Tegra BPMP messaging, Linux interconnect framework, `linux/tegra-icc.h`, DT binding IDs, and generic Tegra MC helpers from `mc.h`.
- Integration role: on Tegra234, the MC driver delegates EMC/LA/PTSA programming to BPMP firmware rather than touching QoS registers directly; the SoC descriptor also configures IRQ masks and channel/carveout capabilities.
- Risks: `tegra234_mc_icc_set()` is a firmware ABI boundary, so structure layout and BPMP IDs must stay exact; returning success when `bwmgr_mrq_supported` is false means some platforms may silently skip runtime bandwidth programming; CPU-cluster peak scaling by `num_channels` is policy-sensitive.
- Study notes: unlike Tegra210/Tegra30, this file is sparse on raw register details and rich in firmware-facing IDs, indicating a shift from kernel-owned MC policy to BPMP-managed policy.
