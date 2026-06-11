# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.h`
- Purpose: shared Hibmc DRM private structures, object conversion helpers, and cross-file function declarations.
- Important symbols/config: `struct hibmc_drm_private` contains MMIO base, DRM device, primary plane, single CRTC, VGA DAC state, and DP state; `HIBMC_MIN_VECTORS/HIBMC_MAX_VECTORS` define IRQ expectations.
- Dependencies: I2C bit-banging types, DRM framebuffer/core types, DP API header.
- Integration role: common driver-local ABI for Hibmc subsystems.
- Risks/study notes: object layout implies a single display pipeline with multiple encoders rather than independent CRTCs.
