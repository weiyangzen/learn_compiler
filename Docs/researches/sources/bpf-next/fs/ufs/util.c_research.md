# Research: sources/bpf-next/fs/ufs/util.c

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/ufs/util.c`
Purpose: Small UFS utility implementations for buffer-head aggregation, special-device encoding, and folio acquisition.

Important symbols/configuration:
- `_ubh_bread_()` and `ubh_bread_uspi()` read a multi-fragment UFS structure into `struct ufs_buffer_head`.
- `ubh_brelse*`, `ubh_mark_buffer_dirty()`, `ubh_sync_block()`, `ubh_bforget()`, `ubh_buffer_dirty()` manage those aggregated buffers.
- `ufs_get_inode_dev()` / `ufs_set_inode_dev()` translate device numbers between Linux `dev_t` and UFS on-disk encoding, with Sun/Sunx86 special handling.
- `ufs_get_locked_folio()` fetches/reads and locks a folio, ensures buffer_heads exist, and handles truncate races.

Dependencies:
- Buffer cache APIs (`sb_bread`, `mark_buffer_dirty`, `write_dirty_buffer`).
- Endian/state helpers from `swab.h` and `ufs.h`.
- Page cache/folio helpers from the VFS.

Integration role:
- Supports superblock/cylinder-group IO and special inode handling used by other UFS files.

Risks:
- Multi-fragment reads are bounded by `UFS_MAXFRAG`; oversized requests fail silently with `NULL`.
- `ufs_get_locked_folio()` logs hard-coded error text mentioning `ufs_change_blocknr`, suggesting older/copied diagnostics.
- Device-number encoding is format-sensitive; wrong `s_flags` would corrupt special inode interpretation.

Study notes:
- The `ufs_buffer_head` abstraction is important because many UFS on-disk objects span multiple fragments.
- Read alongside `util.h` for the accessor macros that sit on top of these buffer helpers.
