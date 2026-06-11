# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nv10_fence.h

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv10_fence.h`
Purpose: defines shared NV10-family fence private/context structures reused by NV17/NV50 paths. Important symbols: `struct nv10_fence_chan` with semaphore object, `struct nv10_fence_priv` with BO/lock/sequence. Dependencies/integration: header is effectively a common ABI for several fence backends. Risks/study notes: `sequence` locking discipline matters because later code increments it under `priv->lock`.
