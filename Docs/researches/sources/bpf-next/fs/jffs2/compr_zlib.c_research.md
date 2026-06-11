# Research: sources/bpf-next/fs/jffs2/compr_zlib.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/compr_zlib.c`
- Purpose: zlib codec backend for JFFS2.
- Important symbols/config: `STREAM_END_SPACE`, global `deflate_mutex`/`inflate_mutex`, shared `z_stream` objects `def_strm`/`inf_strm`, workspace alloc/free helpers, and registered descriptor `jffs2_zlib_comp`.
- Dependencies: kernel zlib APIs, workspace sizing helpers, `vmalloc`, and the compressor framework.
- Integration role: default high-compression backend; init allocates long-lived inflate/deflate workspaces and compression uses zlib level 3.
- Risks: shared global streams serialize all zlib activity; compressor assumes `STREAM_END_SPACE` is enough for flush/finalization; decompressor logs inflate errors but still returns `0`, so visible error signaling is weak.
- Study notes: decompression can skip the Adler32 trailer by using negative `wbits` when the zlib header permits it, trading checksum verification for speed.
