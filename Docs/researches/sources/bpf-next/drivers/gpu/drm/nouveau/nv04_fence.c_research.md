# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nv04_fence.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nv04_fence.c`
Purpose: fence backend for very old NV04-style channels using NVSW reference writes/reads. Important symbols: `nv04_fence_emit`, `nv04_fence_read`, `nv04_fence_context_new/del`, `nv04_fence_create`. Dependencies/integration: plugs into generic `nouveau_fence_priv` / `nouveau_fence_chan`. Risks/study notes: sync between channels is unsupported (`-ENODEV`), so only basic per-channel sequencing exists.
