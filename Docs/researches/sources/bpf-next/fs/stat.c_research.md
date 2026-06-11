# Research: sources/bpf-next/fs/stat.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/stat.c`
- Purpose: generic VFS stat/statx/readlink syscall plumbing and attribute-fill helpers.
- Important symbols: `generic_fillattr()`, `vfs_getattr[_nosec]()`, `vfs_statx_path()`, syscall adapters (`stat`, `newfstatat`, `statx`, compat variants), inode byte-accounting helpers.
- Dependencies: VFS path lookup, security hooks, idmapped mounts, user-copy code, tracepoints.
- Integration role: SquashFS likely relies on the generic getattr path because no SquashFS-specific `getattr` implementation is visible in this subset; its `statfs` hook is separate in `super.c`.
- Risks: very broad ABI surface with many compat structs. For filesystem implementers, the important risk is omission: if no inode `getattr` is provided, VFS will report what is currently in the inode.
- Study notes: `generic_fillattr()` maps uid/gid through the mount idmap, which matters because SquashFS sets raw inode ownership in `inode.c`.
