# Research: sources/bpf-next/drivers/gpu/drm/mcde/mcde_drm.h

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_drm.h`
Shared MCDE driver header exposing top-level registers, `enum mcde_flow_mode`, `struct mcde`, and cross-file entry points for DSI/display/clock-divider code. It shows the central runtime state (`bridge`, `connector`, `pipe`, clocks, regulators, flow locks/counters, MMIO base), so it is the main map for how `mcde_drv.c`, `mcde_display.c`, and `mcde_dsi.c` collaborate.
