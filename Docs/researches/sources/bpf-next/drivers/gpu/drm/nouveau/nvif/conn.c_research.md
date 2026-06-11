# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/conn.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/conn.c`
Purpose: NVIF connector object wrapper plus HPD event construction. Important symbols: `nvif_conn_ctor/dtor`, `nvif_conn_event_ctor`. Dependencies/integration: created from `nvif_disp`, translates kernel ABI enum values into `conn->info.type`. Risks/study notes: only visible connector type translation is provided; unsupported types fall through silently.
