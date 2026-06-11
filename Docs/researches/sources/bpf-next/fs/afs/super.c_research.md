# Research: sources/bpf-next/fs/afs/super.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/super.c`
- Purpose: filesystem type registration, mount option parsing, superblock setup/destruction, inode slab management, and `statfs`.
- Important symbols/configuration: `afs_fs_type`, `afs_fs_parameters`, `afs_parse_source()`, `afs_validate_fc()`, `afs_get_tree()`, `afs_fill_super()`, `afs_alloc_inode()`, `afs_kill_super()`, `afs_get_volume_status_operation`.
- Dependencies: VFS `fs_context`, cell/volume lookup, key acquisition, dynroot support, xattrs, netfs writeback hooks, vnode invalidation/mmap callback work, and mountpoint timer shutdown.
- Integration role: translates mount syntax into `afs_fs_context`, reuses or creates superblocks, activates volumes, and seeds root inode/dentry behavior.
- Risks: source parsing encodes AFS-specific syntax (`%` vs `#`, `.readonly`, `.backup`, `none`); alias detection can switch cells mid-validation; inode allocator must reset reused slab fields correctly to avoid stale state leakage.
- Study notes: read mount parsing and validation first, then inode allocation/reset logic; this file is the mount-time entry point into the rest of the subsystem.
