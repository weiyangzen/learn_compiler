# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/seq.h

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/seq.h`
Macro wrapper over the bus `hwsq` API, renamed for clock scripts (`clk_init`, `clk_mask`, `clk_wait`, etc.). It keeps `nv50.c` readable and ties the clock layer to hardware-sequencer infrastructure without adding new logic.
