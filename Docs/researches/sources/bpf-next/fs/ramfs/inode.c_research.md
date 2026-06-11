# Research: sources/bpf-next/fs/ramfs/inode.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/ramfs/inode.c`
- **Purpose:** Core ramfs filesystem implementation: inode creation, directory operations, mount option parsing, superblock setup, and filesystem registration.
- **Important symbols/config:** `ramfs_get_inode`, `ramfs_mknod`, `ramfs_mkdir`, `ramfs_create`, `ramfs_symlink`, `ramfs_tmpfile`; mount option state in `ramfs_fs_info`; fs context ops `ramfs_context_ops`; filesystem type `ramfs_fs_type`. Only parsed mount option is `mode`.
- **Dependencies:** Uses generic simplefs helpers (`simple_lookup`, `simple_dir_operations`, `simple_statfs`, etc.), security xattr initialization hooks, page symlink support, and ramfs file ops from the MMU/NOMMU-specific source.
- **Integration role:** This is the ramfs entry point registered at `fs_initcall`. It binds the generic inode/file operations together and exposes the mountable `ramfs` filesystem.
- **Risks:** Ramfs has no size limits or reclaim policy visible here; pages are marked unevictable and inode mappings use `GFP_HIGHUSER`. Mount-option parsing intentionally ignores unknown options for compatibility.
- **Study notes:** `ramfs_get_inode()` is the best overview function: it shows how file type drives inode ops/fops and how ramfs relies almost entirely on generic VFS/pagecache machinery.
