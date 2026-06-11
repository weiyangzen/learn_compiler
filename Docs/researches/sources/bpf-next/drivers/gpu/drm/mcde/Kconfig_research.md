# Research: sources/bpf-next/drivers/gpu/drm/mcde/Kconfig

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/Kconfig`
Build-time enablement for the ST-Ericsson MCDE DRM driver as `CONFIG_DRM_MCDE`, constrained to DRM+CMA+OF+COMMON_CLK and ARM/COMPILE_TEST. It selects the GEM DMA/simple KMS/bridge/DSI stack the C sources rely on; the help text confirms the module name `mcde_drm`.
