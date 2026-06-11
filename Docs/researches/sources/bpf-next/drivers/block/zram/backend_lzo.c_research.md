# Research: sources/bpf-next/drivers/block/zram/backend_lzo.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/backend_lzo.c`
Purpose: zcomp backend for classic LZO compression. Important symbols: `lzo_create()` allocates `LZO1X_MEM_COMPRESS` workspace, `lzo_compress()` uses `lzo1x_1_compress`, `lzo_decompress()` uses `lzo1x_decompress_safe`, and `backend_lzo` is named `"lzo"`. Dependencies/integration: relies on kernel LZO library and uses no extra backend parameters or shared driver data.

Risks/study notes: setup/release hooks are no-ops, so this is one of the simplest backends. It returns raw LZO error codes for failures rather than mapping them to `-EINVAL`, unlike several other backends.
