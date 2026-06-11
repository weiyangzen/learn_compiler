# Research: sources/bpf-next/fs/jffs2/compr_lzo.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/compr_lzo.c`
- Purpose: LZO codec backend for JFFS2.
- Important symbols/config: global workspaces `lzo_mem` and `lzo_compress_buf`, `deflate_mutex`, `alloc_workspace()`, `jffs2_lzo_compress()`, `jffs2_lzo_decompress()`, and registered descriptor `jffs2_lzo_comp`.
- Dependencies: kernel LZO API (`lzo1x_1_compress`, `lzo1x_decompress_safe`), `vmalloc/vfree`, and the compressor registration API from `compr.h`.
- Integration role: provides a high-priority fast codec; can be selected directly (`FORCELZO`) or favored by policy mode.
- Risks: single global workspace serializes all LZO compression calls; compression copies through a shared temp buffer before writing to caller output; init failure must free both workspaces.
- Study notes: scratch size is `lzo1x_worst_compress(PAGE_SIZE)`, so this backend is tuned around page-sized writes rather than arbitrary large chunks.
