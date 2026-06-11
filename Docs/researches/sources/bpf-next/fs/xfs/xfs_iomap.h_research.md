# Research: sources/bpf-next/fs/xfs/xfs_iomap.h

Source group: `group-003703-0f127b3b86a1`
Grouped report: `Docs/researches/groups/group-003703-0f127b3b86a1_research.md`

## `sources/bpf-next/fs/xfs/xfs_iomap.h`
- Purpose: public declarations for XFS iomap helpers and ops tables.
- Important symbols: prototypes for `xfs_iomap_write_direct`, `xfs_iomap_write_unwritten`, `xfs_iomap_eof_align_last_fsb`, `xfs_iomap_inode_sequence`, `xfs_bmbt_to_iomap`, `xfs_zero_range`, and `xfs_truncate_page`; exported iomap ops tables for buffered/direct/read/seek/xattr/DAX/zoned/atomic paths.
- Integration/dependencies: consumed by file and inode code that needs iomap entrypoints or truncate/zero helpers.
- Risks: `xfs_aligned_fsb_count` affects reservation sizing and therefore quota/free-space accounting behavior.
- Study notes: the header exposes the high-level write-path variants clearly; the complexity lives in `xfs_iomap.c`.
