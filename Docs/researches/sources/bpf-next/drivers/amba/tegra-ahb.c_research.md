# Research: sources/bpf-next/drivers/amba/tegra-ahb.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/amba/tegra-ahb.c`
Purpose: NVIDIA Tegra AHB tuning driver that programs arbitration, USB priority, and memory prefetch registers, and preserves them across suspend/resume.

Important symbols/configuration: Register offsets/macros cover arbitration, “gizmo” tuning, prefetch settings, and SMMU-init handshake. `tegra_ahb_gizmo[]` lists saved/restored registers. `tegra_ahb_enable_smmu()` is exported under `CONFIG_TEGRA_IOMMU_SMMU` and sets `AHB_ARBITRATION_XBAR_CTRL_SMMU_INIT_DONE`. `tegra_ahb_gizmo_init()` programs fast rearbitration, immediate service for USB paths, priority weights, and prefetch configs. `tegra_ahb_probe()` allocates state, corrects legacy DT base addresses ending in `0x4`, maps MMIO, and initializes hardware.

Dependencies: Platform driver model, OF matching (`nvidia,tegra30-ahb`, `nvidia,tegra20-ahb`), MMIO helpers, Tegra AHB/SMMU integration.

Integration role: SoC-level performance/configuration driver rather than a generic bus layer. It also exposes a synchronization point for Tegra SMMU bring-up.

Risks: The DT base-address workaround mutates the resource in place, which is practical but notable. Register programming is hardware-specific and assumes the predefined initialization values are safe for all matched compatibles.

Study notes: Suspend/resume simply snapshots/restores the listed register set; the runtime initialization logic is separate and not replayed on resume.
