# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/conn.c

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/conn.c`
Purpose: connector object construction from VBIOS connector entries, especially HPD GPIO translation. Important symbols: `nvkm_conn_ctor()`, `nvkm_conn_new()`, `nvkm_conn_del()`, static HPD translation table. Dependencies/integration: consumes BIOS `nvbios_connE`, GPIO lookup, and hangs connectors off `nvkm_disp`. Risks/study notes: HPD bitfields are normalized via `ffs()` and a small translation table; unknown/invalid BIOS HPD encodings degrade to logged errors and unset HPD.
