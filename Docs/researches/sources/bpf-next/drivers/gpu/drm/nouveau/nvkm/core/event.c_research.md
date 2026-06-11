# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/event.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/event.c`
Purpose: backend event subscription framework with refcounted enable/disable, notifier list management, and dispatch. Important symbols: `nvkm_event_get/put`, `nvkm_event_ntfy_add/del/allow/block`, `nvkm_event_ntfy`, `__nvkm_event_init`. Dependencies/integration: underpins NVKM event objects and subdev interrupt/event fanout. Risks/study notes: allowed/running state and wait-vs-nonwait insertion semantics are subtle; lock ordering across `refs_lock` and `list_lock` is key.
