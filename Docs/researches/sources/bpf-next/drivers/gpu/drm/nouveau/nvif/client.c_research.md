# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/client.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/client.c`
Purpose: constructs/destroys top-level NVIF clients and forwards suspend/resume to the backend driver. Important symbols: `nvif_client_ctor/dtor`, `nvif_client_suspend/resume`. Dependencies/integration: wraps `nvif_object_ctor` with `NVIF_CLASS_CLIENT`; used after `nvif_driver_init`. Risks/study notes: self-parenting case in ctor (`parent == client`) is explicitly handled.
