# Research: sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/Kconfig

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/Kconfig`
- Purpose: Kconfig entry for the Atmel HLCDC DRM driver.
- Important symbols/configuration: `CONFIG_DRM_ATMEL_HLCDC` is `tristate`; depends on `DRM`, `OF`, `COMMON_CLK`, and either `MFD_ATMEL_HLCDC && ARM` or `COMPILE_TEST`; selects DRM DMA/KMS/panel helpers.
- Dependencies: expects the Atmel HLCDC MFD parent to provide the underlying controller resources on real ARM targets.
- Integration role: build-time gate for the whole `drivers/gpu/drm/atmel-hlcdc/` subtree.
- Risks: `COMPILE_TEST` permits non-target builds, so runtime assumptions still rely on correct DT/MFD integration.
- Study notes: selecting `DRM_CLIENT_SELECTION` implies the generic client path is used instead of older fbdev-only bring-up.
