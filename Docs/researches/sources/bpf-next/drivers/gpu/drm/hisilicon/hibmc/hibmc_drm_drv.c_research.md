# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.c`
- Purpose: top-level PCI DRM driver for Hibmc, including MMIO mapping, power/reset sequencing, KMS assembly, VRAM helper setup, and MSI interrupt registration.
- Important symbols/config: two-vector MSI model (`hibmc-vblank`, `hibmc-hpd`); DP support is runtime-detected by reading `HIBMC_DP_HOST_SERDES_CTRL`; dumb buffers are created with 128-byte pitch alignment via VRAM helper.
- Dependencies: PCI, DRM core/helpers, Hibmc DE/VDAC/DP subsystems, DP interrupt registers, power/current-gate helpers.
- Integration role: central entrypoint that wires DE, optional DP, and VGA DAC into one DRM device and registers it with userspace.
- Risks/study notes: DP presence detection is heuristic (`readl()` nonzero); threaded IRQ setup depends on vector ordering from `pci_alloc_irq_vectors()`; teardown uses generic atomic shutdown and does not show subsystem-specific cleanup beyond managed resources.
