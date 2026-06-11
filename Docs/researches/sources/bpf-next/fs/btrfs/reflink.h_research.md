# Research: sources/bpf-next/fs/btrfs/reflink.h

Source group: `group-003540-c63478bc0efb`
Grouped report: `Docs/researches/groups/group-003540-c63478bc0efb_research.md`

## `sources/bpf-next/fs/btrfs/reflink.h`
- Purpose: public declaration for Btrfs’ reflink/dedupe entry point.
- Important symbols/configuration: `btrfs_remap_file_range()` matches the VFS remap-style signature and is the only exported interface here.
- Dependencies: only basic Linux types and `struct file`.
- Integration role: thin header consumed by higher-level Btrfs file operation code.
- Risks/study notes: no policy lives here; all behavioral constraints are implemented in `reflink.c`.
