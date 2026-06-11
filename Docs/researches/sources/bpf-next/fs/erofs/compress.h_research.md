# Research: sources/bpf-next/fs/erofs/compress.h

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/compress.h`
- Purpose: shared decompression ABI for EROFS compressed data paths.
- Important symbols: `struct z_erofs_decompress_req`, `struct z_erofs_decompressor`, short-lived page markers, stream context `z_erofs_stream_dctx`, `z_erofs_decomp[]`, and helpers like `z_erofs_fixup_insize()` / `z_erofs_stream_switch_bufs()`.
- Dependencies/integration: included by all decompressor implementations and by compressed-data core code elsewhere. It abstracts algorithm-specific config/init/decompress hooks.
- Risks: uses `page->private` conventions (`Z_EROFS_SHORTLIVED_PAGE`) and sentinel pointer values, so invariants are fragile if reused incorrectly.
- Study notes: `decompress()` returns `const char *`: `NULL` means success, a string means corruption/reason, and `ERR_PTR()` is used for kernel errors. That convention is important across backends.
