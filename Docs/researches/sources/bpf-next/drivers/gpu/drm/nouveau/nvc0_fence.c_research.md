# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvc0_fence.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvc0_fence.c`
Purpose: adapts NV84 fence flow to NVC0/NV906F semaphore methods. Important symbols: `nvc0_fence_emit32/sync32`, `nvc0_fence_context_new`, `nvc0_fence_create`. Dependencies/integration: reuses NV84 infrastructure and only swaps low-level command encoding. Risks/study notes: minimal wrapper, so bugs here are likely command-packet semantic mismatches rather than lifecycle issues.
