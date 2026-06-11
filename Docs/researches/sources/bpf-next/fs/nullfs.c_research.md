# Research: sources/bpf-next/fs/nullfs.c

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/nullfs.c`
- Purpose: minimal in-kernel “empty immutable filesystem” implementation.
- Important symbols/functions: `nullfs_fs_fill_super()` builds a single root inode/dentry, marks the root inode immutable, and uses `make_empty_dir_inode()`; `nullfs_fs_get_tree()` uses `get_tree_single()`; `nullfs_init_fs_context()` forces `fc->global = true`, `SB_NOUSER`, and `SB_I_NOEXEC | SB_I_NODEV`.
- Dependencies/integration: only depends on generic VFS helpers like `simple_statfs`, `new_inode`, `d_make_root`, and anonymous-superblock teardown via `kill_anon_super`.
- Risks and study notes: intentionally has no export ops, xattrs, or mount parameter parsing; comments state it is a single global instance for now, so multi-instance support would require structural changes.
