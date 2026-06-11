# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_uvmm.h

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_uvmm.h`
Purpose: declares UVMM data structures and public ioctl/helpers. Important symbols: `struct nouveau_uvmm`, `nouveau_uvma_region`, `nouveau_uvma`, `nouveau_uvmm_bind_job[_args]`, conversion macros, lock helpers, and `nouveau_uvmm_fini/ioctl_*`. Dependencies/integration: exposes the internal objects consumed by scheduler, BO migration, and ioctl paths. Risks/study notes: `nouveau_uvma` embeds `drm_gpuva`, so lifetime rules must stay aligned with DRM GPUVA ownership.
