# Research: sources/bpf-next/drivers/gpu/drm/aspeed/Kconfig

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/aspeed/Kconfig`
- Purpose: Kconfig entry for the platform ASPEED BMC display controller driver.
- Important symbols/config: `config DRM_ASPEED_GFX`, depends on `DRM && OF && MMU`, gates real builds on `ARCH_ASPEED` unless `COMPILE_TEST`, and selects DMA/CMA/DRM helper infrastructure.
- Dependencies/integration: pulls in DMA GEM helpers and `MFD_SYSCON`, matching the driver’s use of reserved memory, DMA scanout, and SCU regmap access.
- Risks/study notes: the help text scopes support to AST2500 “GFX”, but source files include AST2400/2600-compatible config tables; the visible text is narrower than the code.
