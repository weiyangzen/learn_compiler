# Research: sources/bpf-next/fs/nilfs2/sufile.h

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/sufile.h`
- Purpose: public header for the segment-usage file subsystem.
- Important symbols: `nilfs_sufile_get_nsegments`, `nilfs_sufile_get_ncleansegs`, allocation/stat/query/update APIs, and inline convenience wrappers `nilfs_sufile_scrap`, `nilfs_sufile_free`, `nilfs_sufile_freev`, `nilfs_sufile_cancel_freev`, `nilfs_sufile_set_error`.
- Dependencies: VFS, buffer heads, `mdt.h`, and on-disk NILFS inode definitions.
- Integration role: gives callers in `segment.c`, `recovery.c`, and `super.c` a small surface for segment-state manipulation without exposing implementation details.
- Risks/study notes: the inline wrappers encode whether updates may create missing metadata blocks (`create` flag), which matters for error handling and recovery semantics.
