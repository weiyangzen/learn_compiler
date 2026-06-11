# Research: sources/bpf-next/drivers/block/zram/backend_deflate.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/backend_deflate.c`
Purpose: zcomp backend for zlib/deflate with both compression and decompression streams per execution context. Important symbols: `struct deflate_ctx`, default tuning constants `DEFLATE_DEF_WINBITS` and `DEFLATE_DEF_MEMLEVEL`, parameter normalization in `deflate_setup_params()`, context lifecycle in `deflate_create()/destroy()`, and `backend_deflate` named `"deflate"`. Dependencies/integration: uses `zlib_deflate*`/`zlib_inflate*` APIs and per-context vmalloc’d workspaces sized from zlib helpers.

Risks/study notes: parameter defaults are applied lazily through `zcomp_params`; `level` and `winbits` matter to both workspace sizing and stream init. Error paths collapse backend/library-specific failures to `-EINVAL`, so callers do not get detailed cause information. The backend keeps separate persistent zlib state objects and resets them per request rather than reinitializing them.
