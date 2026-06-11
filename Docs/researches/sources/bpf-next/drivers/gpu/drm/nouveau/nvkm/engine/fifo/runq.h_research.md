# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runq.h

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runq.h`
Runqueue abstraction header. `struct nvkm_runq_func` defines init, interrupt handling, optional ctx-not-valid recovery hook, and idle detection; the file also provides iteration and logging macros. Integration role: PBDMA-centric FIFO generations use this to plug shared `gf100_fifo_intr_pbdma()` into per-gen runqueue decoders. Study note: only a few hooks exist, so most generation differences are expressed by substituting whole `runq_func` tables.
