# Research: sources/bpf-next/drivers/gpu/drm/stm/Kconfig

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/stm/Kconfig`
- Purpose: Kconfig entry points for STM32 DRM support and optional DSI/LVDS bridge drivers.
- Important symbols/config: `CONFIG_DRM_STM`, `CONFIG_DRM_STM_DSI`, `CONFIG_DRM_STM_LVDS`; `DRM_STM` depends on `DRM`, `COMMON_CLK`, and `ARCH_STM32 || COMPILE_TEST`, and selects helper subsystems such as `DRM_GEM_DMA_HELPER`, `DRM_PANEL_BRIDGE`, and `VIDEOMODE_HELPERS`.
- Dependencies: build-time only; optional DSI selects `DRM_DW_MIPI_DSI`, LVDS depends on `DRM_STM`.
- Integration role: controls which objects from `drivers/gpu/drm/stm/Makefile` get built and whether the STM DRM core includes DSI/LVDS output support.
- Risks: `DRM_STM_DSI` and `DRM_STM_LVDS` are independent tristates, so runtime output availability depends on DT plus separate module selection.
- Study notes: module names documented here are `stm-drm` and `lvds`; useful for tracing expected loadable artifacts.
