# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_drv.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/lcdif_drv.c`
- Purpose: Platform/DRM driver wrapper for i.MX LCDIFv3 (`imx-lcdif`), handling probe/remove, mode-config setup, bridge discovery, IRQ hookup, and PM integration.
- Important symbols/config: `lcdif_load()` allocates `lcdif_drm_private`, maps MMIO, acquires `pix`, `axi`, and `disp_axi` clocks, sets 36-bit DMA mask, initializes KMS via `lcdif_kms_init()`, vblank, mode_config limits, IRQ, poll helper, and runtime PM; `lcdif_attach_bridge()` scans OF graph endpoints and instantiates one DRM encoder per endpoint before `drm_bridge_attach()`.
- Dependencies/integration: Uses DRM atomic helpers, GEM DMA helpers, DRM bridge/of helpers, runtime PM, and register constants from `lcdif_regs.h`; delegates actual scanout programming to `lcdif_kms.c`.
- Risks/study notes: Bridge attach loop creates encoders dynamically but stores none in private state, so lifecycle is fully devm/DRM-managed; `lcdif_rpm_resume()` ignores `clk_prepare_enable()` return values, and probe/remove rely on `drm->dev_private`, which is legacy but still common in these drivers.
