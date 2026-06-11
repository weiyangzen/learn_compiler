# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nv10_fence.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv10_fence.c`
Purpose: fence backend for NV10-era channels using class `NV06E` reference registers. Important symbols: `nv10_fence_emit/read`, `nv10_fence_context_new/del`, `nv10_fence_create/destroy`, `struct nv10_fence_priv`. Dependencies/integration: generic fence layer plus optional later reuse by newer chips. Risks/study notes: cross-channel sync remains unsupported here; later generations override only selected pieces.
