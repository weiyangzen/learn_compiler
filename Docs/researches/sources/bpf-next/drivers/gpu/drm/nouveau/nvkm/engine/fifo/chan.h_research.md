# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.h

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.h`
Declares `struct nvkm_chan_func`, `struct nvkm_cctx`, and the generic channel APIs. The function table splits channel requirements into instance block, USERD, RAMFC, and runtime controls (`start/stop/preempt/doorbell_handle`), which is the main template per-generation FIFO backends fill in. This header is the quickest way to understand what a chipset-specific channel file must provide. Risk is architectural only: many invariants are enforced in `nvkm_chan_new_()` against this structure.
