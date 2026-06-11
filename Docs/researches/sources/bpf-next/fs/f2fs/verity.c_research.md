# Research: sources/bpf-next/fs/f2fs/verity.c

Source group: `group-003582-35c72a477bd7`
Grouped report: `Docs/researches/groups/group-003582-35c72a477bd7_research.md`

## `sources/bpf-next/fs/f2fs/verity.c`
Purpose: implements `fsverity_operations` for F2FS. Verity metadata is stored past EOF, aligned to the next 64 KiB boundary, while an xattr stores only the descriptor’s location/size.

Important symbols/configuration:
- `f2fs_verity_metadata_pos()`: layout rule for Merkle tree + descriptor placement.
- `pagecache_read()` / `pagecache_write()`: internal I/O helpers that can access pages beyond `i_size`, unlike normal VFS read/write paths.
- `struct fsverity_descriptor_location`: xattr payload format containing version, descriptor size, and file offset; this is ABI-relevant on-disk metadata.
- `f2fs_begin_enable_verity()` / `f2fs_end_enable_verity()`: setup, persist, and cleanup flow for `FS_IOC_ENABLE_VERITY`.
- `f2fs_get_verity_descriptor()`, `f2fs_read_merkle_tree_page()`, `f2fs_write_merkle_tree_block()`, and `f2fs_verityops`: integration points for generic fs-verity code.

Dependencies/integration role:
- Depends on xattr support (`f2fs_getxattr()`, `f2fs_setxattr()`), inode flags, quota initialization, inline-data conversion, truncate helpers, and `max_file_blocks()` from `super.c`.
- Chosen layout avoids xattr-size and encryption limitations: verity metadata must be encrypted with the file, but xattrs are not.

Risks:
- Crash consistency is delicate: metadata pages must be written before persisting the verity xattr/flag.
- Cleanup on failure truncates beyond-EOF metadata under `i_gc_rwsem[WRITE]`; missing that lock would race GC.
- Descriptor location validation is critical; bad xattr data is treated as corruption and reported via `f2fs_handle_error()`.

Study notes:
- The key design decision is “descriptor pointer in xattr, descriptor content in file data”.
- Compare `begin_enable`/`end_enable` with ext4’s verity flow; the file comments explain the divergence.
