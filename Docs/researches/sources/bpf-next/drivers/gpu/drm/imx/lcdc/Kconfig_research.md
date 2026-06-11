# Research: sources/bpf-next/drivers/gpu/drm/imx/lcdc/Kconfig

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/lcdc/Kconfig`
- Purpose: Kconfig entry for the older i.MX LCDC DRM driver.
- Important symbols/config: `DRM_IMX_LCDC` selects KMS, display-helper, bridge-connector, and GEM DMA support.
- Dependencies: DRM core plus i.MX architecture or compile-test builds.
- Integration role: enables a separate, non-IPUv3 display stack centered on `imx-lcdc.c`.
- Risks: none in logic; feature set is intentionally smaller than the IPUv3 stack.
- Study note: this driver uses `drm_simple_display_pipe`, unlike the more component-heavy IPUv3 design.
