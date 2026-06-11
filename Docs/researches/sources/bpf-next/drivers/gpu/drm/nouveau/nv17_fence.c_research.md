# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nv17_fence.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv17_fence.c`
Purpose: extends NV10 fencing with semaphore-based cross-channel synchronization in VRAM. Important symbols: `nv17_fence_sync`, `nv17_fence_context_new`, `nv17_fence_resume`, `nv17_fence_create`. Dependencies/integration: allocates a VRAM BO for semaphores and creates per-channel DMA objects referencing it. Risks/study notes: sync path relies on `mutex_trylock(&cli->mutex)` and may return `-EBUSY`; callers must tolerate retry behavior.
