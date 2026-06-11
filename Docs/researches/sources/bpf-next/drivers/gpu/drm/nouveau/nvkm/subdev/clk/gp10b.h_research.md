# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gp10b.h

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/gp10b.h`
Defines the lightweight `gp10b_clk` wrapper: base `nvkm_clk`, devfreq pointer, Linux `struct clk *`, cached current rate, and staged `new_rate`. This is purely glue state for `gp10b.c` and inherits most policy from the generic clock core and GK20A devfreq layer.
