# Research: sources/bpf-next/fs/squashfs/xz_wrapper.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/xz_wrapper.c`
- Purpose: XZ codec backend with optional filesystem-specific dictionary settings.
- Important symbols: `squashfs_xz_comp_opts()` validates dictionary-size encoding; `squashfs_xz_init()` creates `xz_dec`; `squashfs_xz_uncompress()` streams BIO segments through `xz_dec_run()` into page-actor output.
- Dependencies: kernel XZ API, bit helpers (`ffs`), page actors.
- Integration role: registered as `squashfs_xz_comp_ops`.
- Risks: `alloc_buffer = 1`, so direct page actors may allocate temp pages for gaps. Dictionary-size validation is essential because malformed values would otherwise drive decompressor allocation/state.
- Study notes: XZ decompression is truly streamed from BIO pages to output pages, unlike the LZ4/LZO wrappers that first flatten input.
