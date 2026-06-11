# Research: sources/bpf-next/drivers/gpu/drm/mcde/Makefile

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/Makefile`
Aggregates the MCDE driver into `mcde_drm.o` from `mcde_drv.o`, `mcde_dsi.o`, `mcde_clk_div.o`, and `mcde_display.o`. The object list mirrors the runtime split: core platform/DRM glue, DSI host/bridge, clock-divider provider, and display-pipeline programming.
