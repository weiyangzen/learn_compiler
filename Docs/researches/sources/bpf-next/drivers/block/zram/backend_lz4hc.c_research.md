# Research: sources/bpf-next/drivers/block/zram/backend_lz4hc.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/backend_lz4hc.c`
Purpose: zcomp backend for high-compression LZ4HC, again with optional dictionary support. Important symbols: `struct lz4hc_ctx`, `lz4hc_setup_params()` defaulting `level` to `LZ4HC_DEFAULT_CLEVEL`, context lifecycle split between raw workspace vs stream objects, and `lz4hc_compress()/decompress()` using HC-specific APIs. Dependencies/integration: kernel LZ4HC APIs plus `zcomp_params` dictionary and level fields; registered as `"lz4hc"`.

Risks/study notes: unlike plain LZ4, release params is a no-op because no shared prepared dictionary object is stored in `drv_data`; dictionary state is rebuilt into the per-context compressor stream per request. Error handling normalizes many library failures to `-EINVAL`. Creation error returns `-EINVAL` rather than `-ENOMEM`, even for allocation-triggered cleanup paths.
