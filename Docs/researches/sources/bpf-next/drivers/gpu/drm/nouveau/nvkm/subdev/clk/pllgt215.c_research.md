# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/pllgt215.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/pllgt215.c`
Implements GT215-style PLL search with optional fractional feedback (`pfN`) support. The algorithm clamps `P`, searches legal `M/N`, optionally derives a 13-bit fractional term, and reports the closest achievable frequency; visible risks are early-return behavior in the fractional path and dependence on BIOS-provided min/max ranges.
