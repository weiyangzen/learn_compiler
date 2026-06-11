# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/gp10b.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/gp10b.c`
Tiny GP10B specialization of GP100 fault handling where the buffer is pinned by physical/inst memory address (`nvkm_memory_addr`) instead of BAR2. Everything else is inherited behavior, so the integration difference is memory-addressing topology rather than interrupt logic.
