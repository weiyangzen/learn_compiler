# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/user.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/user.c`
Purpose: constructs optional usermode fast-path objects for supported modern GPUs. Important symbols: `nvif_user_ctor/dtor`, static `users[]` class table. Dependencies/integration: enables `device->user.func` callbacks such as time reads and doorbells. Risks/study notes: only newer architectures listed here get usermode acceleration.
