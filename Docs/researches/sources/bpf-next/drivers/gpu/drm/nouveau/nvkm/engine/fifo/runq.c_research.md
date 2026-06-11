# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runq.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runq.c`
Minimal allocator/destructor for `nvkm_runq`. It creates runqueue objects from the generation’s `fifo->func->runq` vtable and links them into `fifo->runqs`. Integration role: generic list ownership only; all substantive runqueue behavior lives in per-generation files and `runq.h`.
