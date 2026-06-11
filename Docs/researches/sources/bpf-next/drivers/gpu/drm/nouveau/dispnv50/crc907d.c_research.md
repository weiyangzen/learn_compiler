# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc907d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc907d.c`
- Purpose: `907d` CRC backend describing notifier memory layout and hardware programming for older post-Fermi heads.
- Important symbols: packed `struct crc907d_notifier` with `CRC907D_MAX_ENTRIES = 255`; `crc907d_set_src()` selects SOR/PIOR/DAC/RG/SF sources and binds `HEAD_SET_CONTEXT_DMA_CRC`; `crc907d_ctx_finished()` decodes overflow bits from notifier status. Integration role: plugged into `core907d`/`core917d`. Risk/study note: `get_entry()` always reads `output_crc[0]`; source-specific interpretation is intentionally narrow here.
