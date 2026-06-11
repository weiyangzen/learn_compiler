# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.c`
Core channel-management logic: per-channel context acquisition/release, engine-context binding, preemption, insertion/removal from runlists/groups, error/block/allow state, lookup by instance or channel ID, and the generic channel constructor `nvkm_chan_new_()`. Key dependencies are `cgrp`, `chid`, `runl`, RAMHT, MMU, and DMA object binding; integration role is bridging abstract channel descriptors to allocated instance memory, USERD, RAMFC, pushbuffer context DMA, and scheduler placement. Risks are high due to lock/refcount interactions, blocking/preemption sequencing, and constructor validation rules that must match each generation’s `nvkm_chan_func`.
