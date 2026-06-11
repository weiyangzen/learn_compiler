# Research: sources/bpf-next/fs/ntfs3/inode.c

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/inode.c`
- Purpose: inode instantiation and core file I/O integration for NTFS3, including MFT record parsing, `iget` plumbing, iomap-based read/write mapping, resident/nonresident writeback, symlink reparse handling, and inode creation/link/unlink helpers.
- Key read path: `ntfs_read_mft()` parses one MFT record into VFS inode state by enumerating attributes (`ATTR_STD`, `ATTR_LIST`, `ATTR_NAME`, `ATTR_DATA`, `ATTR_ROOT`, `ATTR_ALLOC`, `ATTR_BITMAP`, `ATTR_REPARSE`, `ATTR_EA_INFO`), loads runlists, sets timestamps/mode/flags, initializes directory or file operations, and validates sequence number/use bits against `MFT_REF`.
- Important dependencies: relies heavily on attribute/run helpers (`mi_read`, `ni_enum_attr_ex`, `run_unpack_ex`, `ntfs_load_attr_list`, `indx_init`, `ni_parse_reparse`, `ntfs_get_wsl_perm`), and on VFS+iomap APIs for file I/O (`iomap_read_folio`, `iomap_writepages`, `iomap_bmap`).
- I/O integration role: `ntfs_iomap_begin()` maps VBO to physical storage via `attr_data_get_block()`, distinguishing inline resident data, mapped extents, sparse holes, delalloc, and unwritten tails; `ntfs_iomap_end()`, `ntfs_iomap_put_folio()`, `ntfs_writeback_range()`, `ntfs_writepages()`, and `ntfs_read_folio()` enforce valid-data semantics (`ni->i_valid`) and handle compressed vs normal files.
- Creation/mutation path: `ntfs_create_inode()` is the high-level constructor for files, dirs, symlinks, devices, and atomic-open creates; it allocates an MFT record, builds standard/name/security/root/data/reparse attributes, inserts ACL/WSL metadata, and finally inserts the new directory entry via `indx_insert_entry()`. `ntfs_link_inode()` and `ntfs_unlink_inode()` wrap hard-link and removal logic around name/index updates.
- Reparse/symlink handling: `ntfs_create_reparse_buffer()`, `ntfs_readlink_hlp()`, `ntfs_translate_junction()`, and `ntfs_get_link()` implement Windows reparse-buffer encoding/decoding and Linux path translation for symlinks and junctions.
- Risks: `ntfs_read_mft()` mixes validation, parsing, and side effects, so partial corruption can be hard to localize; `ntfs_create_inode()` has a long rollback chain across MFT, EA, reparse index, and directory index updates; `inode_read_data()` advances destination by `PAGE_SIZE` rather than `op`, which is intentional only if callers always use page-sized chunks.
- Study notes: this is the main bridge between NTFS metadata and Linux VFS semantics; follow `ntfs_iget5()` for inode cache behavior and `ntfs_iomap_begin()` for how sparse/compressed/resident cases are surfaced to generic iomap code.
