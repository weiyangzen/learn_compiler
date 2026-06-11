# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-nvidia.c

Source group: `group-002047-0cc8e967181b`
Grouped report: `Docs/researches/groups/group-002047-0cc8e967181b_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-nvidia.c`

- `Purpose:` NVIDIA integration layer for the legacy Arm SMMU driver, mainly for Tegra194/Tegra234 MMU-500-based systems with multiple synchronized SMMU instances and memory-controller SID override coordination.
- `Important symbols/config:` `MAX_SMMU_INSTANCES` caps mirrored instances at 2. `struct nvidia_smmu` extends the legacy device with extra MMIO bases and a `tegra_mc` handle. Two impl tables exist: full mirrored behavior and a single-instance fallback.
- `Key logic:` Register writes (`nvidia_smmu_write_reg*`) broadcast across all participating instances, while reads come from instance 0. `nvidia_smmu_tlb_sync()` waits until all mirrored instances quiesce. Fault handlers iterate across instances and all context banks.
- `Integration role:` `nvidia_smmu_probe_finalize()` hands devices to the Tegra memory controller for SID override programming after probe/attach. `nvidia_smmu_init_context()` restricts `pgsize_bitmap` to `PAGE_SIZE` on Tegra194/234 to avoid walk-cache errata with large mappings.
- `Dependencies:` Relies on the Tegra memory controller API (`soc/tegra/mc.h`), DT compatibles, platform resources, and the legacy `arm-smmu.h` driver hooks.
- `Risks:` Multi-instance mirroring means every register/TLB path must stay symmetric; a missed broadcast can desynchronize translation hardware. The page-size restriction is a functional workaround with performance implications.
- `Study notes:` This file is a good example of platform integration beyond simple register quirks: it couples multiple SMMU instances and an external memory-controller programming model into the generic legacy driver.
