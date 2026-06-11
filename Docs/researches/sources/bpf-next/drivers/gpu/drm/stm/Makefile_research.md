# Research: sources/bpf-next/drivers/gpu/drm/stm/Makefile

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/stm/Makefile`
- Purpose: maps STM DRM Kconfig options to object composition.
- Important symbols/config: `stm-drm-y := drv.o ltdc.o`; optional objects `dw_mipi_dsi-stm.o` and `lvds.o`; `obj-$(CONFIG_DRM_STM)` emits `stm-drm.o`.
- Dependencies: Kconfig symbols from the same directory.
- Integration role: shows that the core STM DRM device is only `drv.c + ltdc.c`, while DSI and LVDS are separate platform drivers/modules.
- Risks: none in logic, but linkage split means cross-file symbols must stay exported only where needed through headers, not static assumptions.
- Study notes: useful high-level decomposition of the STM stack: DRM core, LTDC engine, optional Synopsys DSI wrapper, optional LVDS bridge.
