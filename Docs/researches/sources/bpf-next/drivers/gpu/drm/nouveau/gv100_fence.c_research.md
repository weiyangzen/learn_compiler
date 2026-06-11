# Research: sources/bpf-next/drivers/gpu/drm/nouveau/gv100_fence.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/gv100_fence.c`
Overrides fence emit/sync operations for GV100+ channels. `gv100_fence_emit32()` releases a semaphore, inserts a system membar, and triggers a non-stall interrupt; `gv100_fence_sync32()` emits acquire-on-`>=` semaphore waits; `gv100_fence_context_new()` and `gv100_fence_create()` install these hooks on top of the older `nv84` fence framework. Integration role: adapts Nouveau’s generic fence API to the `NVC36F` channel class; risk is that ordering relies on the exact semaphore + membar sequence.
