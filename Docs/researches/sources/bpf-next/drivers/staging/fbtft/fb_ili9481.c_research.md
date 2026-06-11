# Research: sources/bpf-next/drivers/staging/fbtft/fb_ili9481.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9481.c`
ILI9481 driver expressed mostly as a compact `default_init_sequence[]` interpreted by the core, with only rotation handled in code via `set_var()`. Dependencies are minimal: FBTFT plus MIPI DCS helpers. The interesting integration point is the sequence-table format (`-1` command, `-2` delay, `-3` end marker) used repeatedly in this subsystem.
