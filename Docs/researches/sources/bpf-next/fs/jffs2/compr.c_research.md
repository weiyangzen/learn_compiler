# Research: sources/bpf-next/fs/jffs2/compr.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/compr.c`
- Purpose: central JFFS2 compression manager. Maintains the global compressor registry, chooses compression mode per write, dispatches decompression on read, and initializes/exits compiled-in compressor backends.
- Important symbols/config: `jffs2_compressor_list`, `jffs2_compressor_list_lock`, global `jffs2_compression_mode`, `jffs2_is_best_compression()`, `jffs2_selected_compress()`, public `jffs2_compress()`/`jffs2_decompress()`, registration APIs, and init ordering in `jffs2_compressors_init()`.
- Dependencies: `struct jffs2_compressor` from `compr.h`; mount override fields from `jffs2_sb_info.mount_opts`; backend init/exit hooks (`jffs2_zlib_init`, `jffs2_lzo_init`, etc.); Linux list/spinlock/slab APIs.
- Integration role: every data-node write path that wants compression funnels through `jffs2_compress()`, while read paths use `jffs2_decompress()` based on on-flash `comprtype`.
- Risks: global compressor list and per-compressor `usecount` make this subsystem highly stateful; size-selection mode reallocates per-compressor scratch buffers under lock/unlock windows; “best compression” selection only accepts outputs smaller than input; fallback path aliases `*cpage_out` to original input and relies on callers to free via `jffs2_free_comprbuf()`.
- Study notes: compression policy is either global or mount-overridden; “priority” uses first enabled compressor in list order, while “size” and “favourlzo” iterate all compressors and steal the winning backend’s scratch buffer.
