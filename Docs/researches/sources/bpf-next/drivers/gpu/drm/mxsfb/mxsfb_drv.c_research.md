# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_drv.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/mxsfb_drv.c`
- Purpose: Probe/runtime driver for older MXSFB LCDIF generations, including device-type specialization, bridge/panel attachment, IRQ install/uninstall, DRM registration, and PM handling.
- Important symbols/config: `mxsfb_devdata[]` captures per-generation register offsets and capabilities (`has_overlay`, `has_ctrl2`, `has_crc32`); `mxsfb_load()` sets 32-bit DMA mask, optional `axi`/`disp_axi` clocks, runtime PM, KMS init, vblank, bridge hookup, mode-config limits, and IRQs; `mxsfb_fb_create()` rejects framebuffer pitches that do not exactly match width times `cpp[0]`.
- Dependencies/integration: Builds atop helpers in `mxsfb_kms.c` and register macros in `mxsfb_regs.h`; depends on OF matching to pass the right `mxsfb_devdata`.
- Risks/study notes: IRQ installation uses raw `request_irq()` rather than devm; some clock enables ignore return values in helper wrappers; strict pitch validation may reject otherwise legal DRM layouts, which is intentional for this hardware but worth remembering.
