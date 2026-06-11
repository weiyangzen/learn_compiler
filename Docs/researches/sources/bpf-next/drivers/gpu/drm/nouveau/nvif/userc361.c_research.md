# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/userc361.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/userc361.c`
Purpose: implements `nvif_user_func` for C361-style usermode objects. Important symbols: `nvif_userc361_time`, `nvif_userc361_doorbell`, exported `nvif_userc361`. Dependencies/integration: used by `nvif_user_ctor` when matching supported usermode classes. Risks/study notes: timer read uses hi/lo consistency loop; doorbell is a raw MMIO write.
