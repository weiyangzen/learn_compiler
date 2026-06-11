# Research: sources/bpf-next/fs/erofs/fscache.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/fscache.c`
- Purpose: deprecated fscache/on-demand transport for EROFS blobs, including shared-domain cookie management and page-cache fill.
- Important symbols: `erofs_fscache_io`, `erofs_fscache_rq`, `erofs_fscache_read_io_async()`, metadata/data read folio ops, cookie/domain registration helpers, and `erofs_fscache_access_aops`.
- Dependencies/integration: sits on top of `fscache`/`netfs` APIs and reuses `erofs_map_blocks()`/`erofs_map_dev()` for data reads. Shared-domain mode uses a pseudo mount and anonymous inodes for cross-instance blob sharing.
- Risks: multi-level refcounting is dense (`io`, `req`, domain, cookie). Error completion unlocks folios via xarray walks. The feature is explicitly deprecated in Kconfig, so long-term maintenance risk is high.
- Study notes: distinguish three scopes: whole-fs volume registration, per-blob cookie registration, and per-read request/io state. Metadata reads can come from a shared anonymous inode.
