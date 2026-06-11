# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nv84_fence.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv84_fence.c`
Purpose: newer fence backend using per-channel 16-byte semaphore slots in a shared BO, with suspend/resume save-restore and VMA mapping into channel VMMs. Important symbols: `nv84_fence_emit32/sync32`, `nv84_fence_emit/sync/read`, `nv84_fence_context_new/del`, `nv84_fence_suspend/resume/create`. Dependencies/integration: combines fence core, shared BO allocation, `nouveau_vma_new`, runlist/channel ID mapping, and uevent-enabled fence priv. Risks/study notes: fence slot indexing via `nv84_fence_chid()` is central; suspend buffer size depends on `drm->chan_total`.
