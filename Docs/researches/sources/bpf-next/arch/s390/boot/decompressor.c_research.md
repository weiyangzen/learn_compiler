# Research: sources/bpf-next/arch/s390/boot/decompressor.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/decompressor.c`
- Purpose: wrapper around the chosen kernel decompressor for s390 early boot.
- Important symbols/config: selects `BOOT_HEAP_SIZE` based on compression format; includes the relevant `decompress_*` implementation by config; `mem_safe_offset()` exposes safe memory after the decompressor heap; `deploy_kernel()` inflates `_compressed_start.._compressed_end` into the output buffer; `decompress_error()` panics early.
- Dependencies: compression-specific generic sources, boot logging/debug, and linker-provided compressed image symbols.
- Integration/risk/study notes: heap sizing is format-specific and critical; error handling deliberately uses boot panic paths because partial decompression cannot be recovered from.
