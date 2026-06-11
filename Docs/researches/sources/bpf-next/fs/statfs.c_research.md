# Research: sources/bpf-next/fs/statfs.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/statfs.c`
- Purpose: generic VFS `statfs`/`fstatfs` syscall dispatch and mount/superblock flag reporting.
- Important symbols: `vfs_statfs()`, `statfs_by_dentry()`, `calculate_f_flags()`, syscall wrappers and compat adapters.
- Dependencies: security hooks, path lookup, mount/superblock flags, user-copy.
- Integration role: `super.c` provides `squashfs_statfs()` via `super_operations`; this file is the generic syscall-side consumer of that callback.
- Risks: user ABI conversion paths must guard overflow on 32-bit and compat structs; filesystem-specific `statfs` implementations need to fill enough fields for these adapters.
- Study notes: mount flags and superblock flags are merged into `f_flags`, so SquashFS’s read-only nature surfaces here through `SB_RDONLY`/mount flags.
