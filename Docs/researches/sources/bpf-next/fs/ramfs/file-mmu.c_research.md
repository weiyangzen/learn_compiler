# Research: sources/bpf-next/fs/ramfs/file-mmu.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/ramfs/file-mmu.c`
- **Purpose:** MMU-mode regular-file operations for ramfs.
- **Important symbols/config:** `ramfs_file_operations` uses generic buffered IO, `generic_file_mmap_prepare`, `noop_fsync`, splice helpers, `generic_file_llseek`, and a thin `get_unmapped_area` wrapper. `ramfs_file_inode_operations` uses `simple_setattr`/`simple_getattr`.
- **Dependencies:** Pure VFS/generic MM helpers; includes local `internal.h` for exported inode ops declaration.
- **Integration role:** Attached to regular ramfs inodes by `ramfs_get_inode()` in `inode.c` when `CONFIG_MMU` is enabled.
- **Risks:** Very little filesystem-specific logic; correctness depends on generic pagecache/VFS helpers.
- **Study notes:** This is the “minimal ramfs” path. Compare with `file-nommu.c` to see where NOMMU needs explicit page management and resize policy.
