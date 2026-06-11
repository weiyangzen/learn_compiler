# Research: sources/bpf-next/fs/xfs/scrub/xfile.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/scrub/xfile.h`
- Purpose: public interface for scrub temporary files.
- Important symbols: `struct xfile { struct file *file; }`, `XFILE_ALLOC`, `XFILE_MAX_FOLIO_SIZE`, and helpers `xfile_bytes`, `xfile_get_folio`, `xfile_discard`, `xfile_seek_data`.
- Dependencies: VFS inode/file APIs and folio definitions.
- Integration role: minimal wrapper API used by scrub code to hide shmem details.
- Risks: interface exposes raw folios and assumes callers obey locking/lifetime rules from the `.c` file.
- Study notes: `xfile_bytes` reports allocated backing via `i_blocks << SECTOR_SHIFT`, not logical file length.
