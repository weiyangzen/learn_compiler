# Research: sources/bpf-next/drivers/gpu/drm/pl111/pl111_versatile.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_versatile.c`
- Platform adaptation layer for ARM reference boards (Integrator, IM-PD1, Versatile, RealView, Versatile Express). It translates DT/syscon presence into PL11x variant quirks and board-specific connector-mux programming.
- Important symbols: `pl111_versatile_init()` selects `priv->variant` and optional `variant_display_enable/disable` callbacks; `pl111_vexpress_clcd_init()` uses the VExpress config bus to mux DVI between motherboard/core-tile graphics.
- Dependencies: OF matching, syscon/regmap, VExpress config API, DRM fourcc definitions, and `pl111_drm.h` variant structures/register constants.
- Integration role: overrides generic PL110/PL111 assumptions with board-level register layout quirks, pixel-format capability tables, broken clock/vblank flags, and connector power/mux sequencing.
- Risks/study notes: `versatile_syscon_map` is a file-global singleton, so the code assumes effectively one active syscon context; several enable callbacks log unsupported formats but still continue, which can degrade into misprogrammed output instead of hard failure.
