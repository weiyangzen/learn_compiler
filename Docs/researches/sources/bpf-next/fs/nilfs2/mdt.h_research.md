# Research: sources/bpf-next/fs/nilfs2/mdt.h

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/mdt.h`
- Purpose: declares the in-memory interface for NILFS metadata files (`DAT`, `CPFILE`, `SUFILE`, `IFILE`-style objects), including locking, shadow copies, dirty tracking, and block access helpers.
- Important symbols: `struct nilfs_shadow_map` snapshots bmap state plus shadow page cache state; `struct nilfs_mdt_info` hangs off `inode->i_private` and carries `mi_sem`, blockgroup locks, entry sizing, allocator cache, shadow map, and group geometry.
- Core helpers: `NILFS_MDT()` and `nilfs_is_metadata_file_inode()` treat `i_private` as the metadata-file discriminator; `nilfs_mdt_mark_dirty()` / `nilfs_mdt_clear_dirty()` toggle `NILFS_I_DIRTY`; `nilfs_mdt_cno()` reads current checkpoint number from `the_nilfs`.
- Dependencies: VFS `inode`, buffer heads, blockgroup locking, `nilfs.h` inode state bits, and page/shadow-cache support from `page.h`.
- Integration role: this header is the glue layer that lets metadata-file implementations share common block lookup, shadowing, and dirty-state semantics.
- Risks/study notes: `i_private != NULL` is a strong assumption for metadata inode identification; shadow-map correctness depends on careful pairing of setup/save/restore/clear calls; `mi_sem` and per-blockgroup locks imply multi-level locking that callers must respect.
