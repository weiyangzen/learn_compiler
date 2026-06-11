# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/conn.h

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/conn.h`
Purpose: connector struct definition and logging helpers. Important symbols: `struct nvkm_conn`, `CONN_ERR/DBG/TRACE`. Dependencies/integration: wraps BIOS connector metadata and joins the display connector list. Risks/study notes: mostly structural, but the logging macros show the canonical connector identity tuple: index, location, type.
