# Research: sources/bpf-next/fs/erofs/dir.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/dir.c`
- Purpose: directory iteration for EROFS.
- Important symbols: `erofs_fill_dentries()`, `erofs_readdir()`, and `erofs_dir_fops`.
- Dependencies/integration: reads directory blocks through `erofs_bread()`, interprets `struct erofs_dirent`, and optionally issues page-cache readahead based on `dir_ra_bytes`.
- Risks: strict on-disk validation around `nameoff`, name lengths, and max block size; corrupt entries return `-EFSCORRUPTED`. Dot emission is special-cased when `dot_omitted` is set on the inode.
- Study notes: `ctx->pos` is treated as a byte offset into directory data, not a slot index. The filesystem can omit the `.` entry on disk and synthesize it at EOF.
