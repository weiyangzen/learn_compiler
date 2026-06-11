# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.h`
- Purpose: exports DU-facing hooks to enable/disable the DSI pixel clock path around atomic bridge sequencing.
- Important symbols: `rcar_mipi_dsi_pclk_enable()` and `rcar_mipi_dsi_pclk_disable()`.
- Dependencies/configuration: controlled by `CONFIG_DRM_RCAR_MIPI_DSI`; disabled builds provide empty inline stubs.
- Integration role: allows the DU side to coordinate DSI startup before video transmission.
- Risks: no return value on disable, and the enable stub silently does nothing when support is absent.
- Study notes: this is a bridge-control shim, not a full public host API.
