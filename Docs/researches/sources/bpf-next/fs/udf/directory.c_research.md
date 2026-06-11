# Research: sources/bpf-next/fs/udf/directory.c

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/directory.c`
- Implements low-level directory entry parsing, verification, iteration, rewriting, and block-extension helpers around `struct fileIdentDesc`.
- Important pieces are `udf_verify_fi()`, `udf_fiiter_init()`, `udf_fiiter_advance()`, `udf_fiiter_release()`, `udf_fiiter_write_fi()`, `udf_fiiter_update_elen()`, `udf_fiiter_append_blk()`, and the AD access helpers `udf_get_fileshortad()` / `udf_get_filelongad()`.
- Dependencies include ECMA-167 descriptor layouts, CRC-ITU-T, extent mapping (`inode_bmap`, `udf_next_aext`, `udf_write_aext`), metadata-buffer tracking, and block readahead.
- Integration role: this is the shared directory walker/editor used by readdir and by metadata operations that need to inspect or rewrite file identifier descriptors.
- Risks: iterator init uses `kmalloc(... | __GFP_NOFAIL)` on the assumption that verified-directory operations must not fail mid-update; corruption checks are strict and return `-EFSCORRUPTED` for oversize entries, bad CRC lengths, misaligned `impUse`, and extent holes.
- Study notes: the iterator supports both AD-in-ICB directories and block-backed directories. It can span two buffer_heads because a file identifier or its name can cross a block boundary, and writeback recomputes descriptor CRC/tag checksum after edits.
