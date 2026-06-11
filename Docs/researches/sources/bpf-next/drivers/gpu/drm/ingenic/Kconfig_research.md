# Research: sources/bpf-next/drivers/gpu/drm/ingenic/Kconfig

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/ingenic/Kconfig`
- Purpose: Kconfig for Ingenic DRM support, optional IPU second-primary-plane support, and optional DW-HDMI wrapper.
- Important symbols/config: `DRM_INGENIC`; `DRM_INGENIC_IPU`; `DRM_INGENIC_DW_HDMI`; selects bridge/KMS/display-helper/GEM DMA/regmap infrastructure.
- Dependencies: MIPS or compile-test, CMA, OF, COMMON_CLK, DRM core; DW-HDMI support is limited to `MACH_JZ4780`.
- Integration role: defines which parts of the Ingenic display stack are compiled and whether the LCD controller runs standalone or with an IPU component.
- Risks: enabling IPU changes topology and atomic constraints materially.
- Study note: unlike the i.MX IPUv3 stack, the optional IPU here is modeled as an extra plane layered into one LCDC driver.
