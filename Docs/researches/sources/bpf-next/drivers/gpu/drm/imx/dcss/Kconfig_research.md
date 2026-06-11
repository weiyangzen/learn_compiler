# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/Kconfig

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/Kconfig`
- Purpose: config option for the older i.MX8MQ DCSS DRM driver.
- Important symbols: `config DRM_IMX_DCSS`, helper selections, architecture dependency, short help text.
- Dependencies: DRM/Kconfig symbols and `IMX_IRQSTEER`.
- Integration role: gates inclusion of the monolithic DCSS stack in `dcss/`.
- Risks: targeted to i.MX8MQ specifically despite `COMPILE_TEST` support.
- Study notes: uses DMA GEM helper like the newer DC driver, but otherwise a different architecture.
