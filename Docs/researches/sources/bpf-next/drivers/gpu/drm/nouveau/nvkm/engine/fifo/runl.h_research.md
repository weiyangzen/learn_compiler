# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runl.h

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runl.h`
Type definitions and APIs for runlists and per-engine host state. `struct nvkm_engn_func` models engine-side FIFO hooks (context identification, MMU-fault trigger, bind, RAMHT ops), while `struct nvkm_runl_func` models hardware runlist behavior (entry encoding, commit, wait, block/allow, preempt). Integration role: this is the abstraction layer that let newer FIFO generations share `runl.c` while varying only encoding/register operations. Study note: `runqs`, `size`, `insert_cgrp`, and `preempt` are the fields that most clearly separate NV50/Fermi/Volta/Turing generations.
