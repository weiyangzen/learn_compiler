# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/base.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/base.c`
Generic BAR subdevice control. It exposes BAR1/BAR2 VMM accessors and reset/init/fini helpers, centralizes flush dispatch, and wires the BAR object into the subdevice lifecycle; integration is with instmem and VMM code, especially BAR2 availability state.
