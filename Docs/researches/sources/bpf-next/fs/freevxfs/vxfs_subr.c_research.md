# Research: sources/bpf-next/fs/freevxfs/vxfs_subr.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/freevxfs/vxfs_subr.c`
- Purpose: shared VxFS read-path helpers for page access, buffer reads, and address-space operations for block-mapped files.
- Important symbols: `vxfs_aops`, `vxfs_get_page()`, `vxfs_put_page()`, `vxfs_bread()`, internal `vxfs_getblk()`, `vxfs_read_folio()`, `vxfs_bmap()`.
- Dependencies/integration: `vxfs_bmap1()` supplies logical-to-physical mapping; VFS block helpers `block_read_full_folio()` and `generic_block_bmap()` handle generic pagecache IO.
- Risks: write/create path is nominally present in `vxfs_getblk()` signature but unsupported in practice; failures collapse to `-EIO` or null buffers without richer diagnosis.
- Study notes: this file is the bridge between VxFS’s custom extent logic and the kernel’s generic buffered-read infrastructure.
