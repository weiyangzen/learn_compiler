# Research: sources/bpf-next/fs/debugfs/internal.h

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/debugfs/internal.h`
- Purpose: internal debugfs shared declarations for inode-private metadata, proxy fops, and per-dentry file-state.
- Important symbols/configuration: `struct debugfs_inode_info` stores union of raw backend handler pointers (`real_fops`, `short_fops`, `automount`) plus `aux`; `DEBUGFS_I()` accessor; `struct debugfs_fsdata` tracks `active_users`, drained completion, cancellations list/mutex, and method bitmask (`HAS_READ`, `HAS_WRITE`, `HAS_LSEEK`, `HAS_POLL`, `HAS_IOCTL`).
- Dependencies: Linux inode, list, mutex, completion, refcount types; consumed by both `inode.c` and `file.c`.
- Integration role: the ABI between debugfs inode creation and runtime proxying/removal logic.
- Risks: `raw` union member must be interpreted consistently with creation path; `debugfs_fsdata` lifetime is tied to dentry release and concurrent file operations.
- Study notes: use this header as the map for how `inode.c` seeds per-inode metadata and how `file.c` resolves backend operations.
