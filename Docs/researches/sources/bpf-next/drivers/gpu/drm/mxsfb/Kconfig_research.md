# Research: sources/bpf-next/drivers/gpu/drm/mxsfb/Kconfig

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/mxsfb/Kconfig`
- Purpose: Kernel configuration surface for the MXSFB family drivers.
- Important symbols/config: Defines hidden umbrella `DRM_MXS`, plus `DRM_MXSFB` for classic LCDIF/eLCDIF and `DRM_IMX_LCDIF` for LCDIFv3; both depend on `DRM`, `OF`, and clocks, and select DRM helpers, GEM DMA helpers, panel/bridge support, and client selection.
- Dependencies/integration: Drives whether `mxsfb.o` and `imx-lcdif.o` are built; config text documents supported SoCs and resulting module names.
- Risks/study notes: Split between old and v3 hardware is explicit; runtime code assumes corresponding DT compatibles and clock naming conventions match the selected driver.
