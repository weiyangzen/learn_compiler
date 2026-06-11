# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/tegra.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/tegra.h`
Tegra platform wrapper around `nvkm_device`. `struct nvkm_device_tegra` adds MMIO regs, reset/clock/regulator handles, IOMMU allocator state, and speedo metadata; `nvkm_device_tegra_func` exposes IOMMU/reference-clock/VDD requirements. Integration role is SoC-specific device instantiation. Risks are platform-resource dependency mismatches and IOMMU address-space coordination.
