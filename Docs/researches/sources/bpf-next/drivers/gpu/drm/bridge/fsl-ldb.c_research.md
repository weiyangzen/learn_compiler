# Research: sources/bpf-next/drivers/gpu/drm/bridge/fsl-ldb.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/fsl-ldb.c`
- Purpose: generic Freescale/NXP LDB bridge for multiple SoCs, programming LDB/LVDS control registers and exposing LVDS bus-format negotiation.
- Important symbols/config: per-SoC `fsl_ldb_devdata` with register offsets/quirks; `fsl_ldb_link_frequency()` chooses 7x or 3.5x pixel clock depending on dual-link; `atomic_enable()` interprets negotiated LVDS format (SPWG/JEIDA, 18/24bpp) and enables channels/LVDS analog block.
- Dependencies/integration: DRM bridge/panel bridge, syscon regmap, clock framework, OF graph for channel/panel discovery, LVDS dual-link pixel-order helper.
- Risks/study notes: only odd-even dual-link order is supported; unsupported bus formats silently fall back to SPWG24 with a warning; non-single-control SoCs require analog sequencing and short stabilization delay.
