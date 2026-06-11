# Research: sources/bpf-next/fs/squashfs/decompressor.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/decompressor.c`
- Purpose: decompressor registry and setup glue.
- Important symbols: `decompressor[]` maps compression IDs to backend ops; `squashfs_lookup_decompressor()` resolves the filesystem’s compressor; `get_comp_opts()` optionally reads per-filesystem compressor options; `squashfs_decompressor_setup()` creates the runtime stream through the selected thread-op policy.
- Dependencies: `squashfs_read_data()`, `squashfs_comp_opts()`, backend op tables exported from codec wrappers, and `msblk->thread_ops`.
- Integration role: mount-time selection point between on-disk compression format and runtime decompression engine.
- Risks: unsupported codecs are represented by stub ops with `supported = 0`; comp-option parsing errors abort mount. Stream creation ownership differs by backend, so comp-options lifetime must stay paired with thread-op create/destroy behavior.
- Study notes: LZMA is explicitly recognized but unsupported.
