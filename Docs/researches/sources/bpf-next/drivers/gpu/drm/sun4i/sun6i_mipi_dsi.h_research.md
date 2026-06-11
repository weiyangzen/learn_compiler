# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.h

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.h`
Purpose: shared definitions for the DSI driver, including `SUN6I_DSI_TCON_DIV`, per-SoC `sun6i_dsi_variant`, and the runtime `sun6i_dsi` object embedding DRM encoder/connector and `mipi_dsi_host`. Integration is between the implementation file and TCON code.
Study notes: the inline casts define the expected ownership graph; the variant flags only model module-clock presence and whether its rate must be forced.
