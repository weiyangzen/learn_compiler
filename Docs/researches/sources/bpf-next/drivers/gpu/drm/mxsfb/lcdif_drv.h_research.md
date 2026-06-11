# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_drv.h

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_drv.h`
- Purpose: Shared private state and init declaration for the LCDIFv3 driver.
- Important symbols/config: `struct lcdif_drm_private` holds MMIO base, three clocks, IRQ, `drm_device *`, one primary plane container, and one CRTC; helper `to_lcdif_drm_private()` and prototype `lcdif_kms_init()`.
- Dependencies/integration: Included by both `lcdif_drv.c` and `lcdif_kms.c`; the structure defines the cross-file contract for controller state.
- Risks/study notes: No explicit encoder/bridge storage, so bridge/encoder management stays external to this struct; overlay plane support is only noted as a future extension.
