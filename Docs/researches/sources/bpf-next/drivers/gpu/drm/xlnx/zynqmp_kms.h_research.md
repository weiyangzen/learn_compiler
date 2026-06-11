# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_kms.h

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_kms.h`
- Purpose: declares DRM/KMS wrapper type and entrypoints for the DPSUB DRM device.
- Important symbols: `struct zynqmp_dpsub_drm` with embedded `drm_device`, planes, CRTC, and encoder; init/cleanup/vblank handler prototypes.
- Dependencies: DRM core types and `zynqmp_dpsub.h`.
- Integration role: bridges subsystem-private state with the DRM device object.
- Risks: embedded `drm_device` means lifecycle is tied closely to drmm-managed allocation in `zynqmp_dpsub_drm_init()`.
- Study notes: the wrapper exists only when DMA/KMS mode is enabled.
