# Research: sources/bpf-next/fs/tracefs/internal.h

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/tracefs/internal.h`
- Purpose: internal types and flags shared by tracefs core and eventfs.
- Important symbols: `TRACEFS_*` flag bits; `struct tracefs_inode` wrapper around `struct inode`; `struct eventfs_attr`; `struct eventfs_inode` metadata tree with children, entries, saved attrs, kref, and lazy inode number.
- Dependencies: expected by both `inode.c` and `event_inode.c`.
- Integration role: defines the private contract for how tracefs stores extra per-inode state and how eventfs metadata is represented.
- Study notes: `d_fsdata`/`tracefs_inode.private` semantics become easier once these structures are read first.
