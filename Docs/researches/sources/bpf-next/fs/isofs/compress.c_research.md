# Research: sources/bpf-next/fs/isofs/compress.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/compress.c`
Purpose: implements read-only transparent zisofs decompression into page cache pages. Important symbols: global `zisofs_zlib_workspace` and mutex, `zisofs_uncompress_block()`, `zisofs_fill_pages()`, `zisofs_read_folio()`, `zisofs_aops`, `zisofs_init()/cleanup()`. Dependencies/integration: uses `isofs_get_blocks()` / `isofs_bread()` for compressed block retrieval, zlib inflate APIs, and alternate `address_space_operations` selected from inode setup. Risks/study notes: decompression is serialized by a global mutex because the workspace is shared; code handles sink pages and speculative extra-page fill, but page/block boundary logic and partial-page completion are easy places for stale-data or EIO bugs.
