# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_lvds.h

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_lvds.h`
Purpose: public prototype for `sun4i_lvds_init()`. Integration is minimal: TCON code uses it to attach LVDS outputs.
Study notes: no extra config or structures live here; the real behavior is entirely in `sun4i_lvds.c` plus TCON mode programming.
