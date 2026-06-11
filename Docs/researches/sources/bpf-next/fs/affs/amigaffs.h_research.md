# Research: sources/bpf-next/fs/affs/amigaffs.h

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/amigaffs.h`
Purpose: declares AFFS on-disk constants and structs. Important symbols: DOS/MUFS magic values, block type/stype enums, `struct affs_head/tail/root_*`, symlink/data block headers, and protection-bit constants such as `FIBF_*`.
Integration role: binary layout contract for block parsing/serialization throughout AFFS.
Risks/study notes: fields are big-endian (`__be*`); `AFFS_EPOCH_DELTA` defines the UNIX/Amiga epoch bridge; filename/comment sizes and table placement are fixed by these layouts.
