# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nv50_fence.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv50_fence.c`
Purpose: NV50 variant of fence context setup, mostly reusing NV17 logic but with `NV_DMA_IN_MEMORY`. Important symbols: `nv50_fence_context_new`, `nv50_fence_create`. Dependencies/integration: depends on shared `nv10_fence_*`/`nv17_fence_*` helpers and VRAM-backed semaphore BO. Risks/study notes: behavior differences from NV17 are narrow but hardware-class specific, so constructor parameters matter.
