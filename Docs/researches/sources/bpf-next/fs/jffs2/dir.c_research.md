# Research: sources/bpf-next/fs/jffs2/dir.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/dir.c`
- Purpose: directory inode/file operations implementation: lookup, readdir, create/link/unlink, symlink, mkdir/rmdir, mknod, and rename.
- Important symbols/config: exported `jffs2_dir_operations` and `jffs2_dir_inode_operations`; helpers `jffs2_lookup()`, `jffs2_readdir()`, `jffs2_create()`, `jffs2_symlink()`, `jffs2_mkdir()`, `jffs2_rename()`.
- Dependencies: VFS inode/dentry APIs, CRC32 for raw node headers, core JFFS2 write helpers (`jffs2_do_create`, `jffs2_write_dnode`, `jffs2_write_dirent`, `jffs2_do_unlink`, `jffs2_do_link`), and per-inode mutex `f->sem`.
- Integration role: bridges Linux VFS directory semantics to JFFS2’s append-only dirent/inode-node model.
- Risks: multi-step operations often write inode metadata first and dirent second, so failures can leave cleanup paths to reconcile partial state; rename is explicitly non-atomic and documents hard-link fallback on unlink failure; directory entry lookup depends on sorted `dents` and version selection.
- Study notes: symlink/mkdir/mknod all follow a similar two-phase pattern: reserve/write inode node, then reserve/write dirent node, then splice into in-memory lists.
