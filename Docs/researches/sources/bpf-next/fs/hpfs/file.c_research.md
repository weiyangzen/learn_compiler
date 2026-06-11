# Research: sources/bpf-next/fs/hpfs/file.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/file.c`
- Purpose: HPFS regular-file data path: block mapping, read/writeback, truncate, fsync, bmap, and fiemap.
- Important symbols: `hpfs_bmap()`, `hpfs_truncate()`, `hpfs_get_block()`, `hpfs_iomap_begin()`, `hpfs_read_folio()`, `hpfs_writepages()`, `hpfs_write_begin/end()`, `hpfs_fiemap()`, and exported `hpfs_aops`, `hpfs_file_ops`, `hpfs_file_iops`.
- Dependencies: allocation-tree lookup/update via `anode.c`, hotfix remapping via `buffer.c`, classic buffer-head helpers, and iomap/mpage infrastructure.
- Integration role: bridges HPFS’s extent trees to the Linux page cache and VFS file operations.
- Risks/study notes: writes only extend at exact EOF (`iblock<<9 == mmu_private`), and failures trigger manual rollback via `hpfs_write_failed()`. `hpfs_iomap_begin()` rejects write/zero iomap flags, so iomap use here is read/fiemap-oriented, not a full write conversion.
