# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/tegra.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/tegra.c`
Purpose: Tegra platform-device backend for `nvkm_device`, handling clocks, reset, regulator power, optional IOMMU setup, MMIO resource mapping, and SoC-specific construction. Important symbols: `nvkm_device_tegra_power_up/down()`, `nvkm_device_tegra_probe_iommu()`, `nvkm_device_tegra_func`, `nvkm_device_tegra_new()`. Dependencies/integration: uses platform, regulator, reset, clock, IOMMU, and Tegra powergate APIs, then calls `nvkm_device_ctor()` with `NVKM_DEVICE_TEGRA`; unlike PCI it exposes only BAR0/BAR1 resources and named IRQ `"stall"`. Risks/study notes: cleanup is heavily goto-based and config-gated; IOMMU page-size probing and ARM DMA detachment are subtle; compare with `pci.c` to understand the common device abstraction boundaries.
