# Research: sources/bpf-next/include/linux/mount.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mount.h`
- Core VFS mount interface describing `struct vfsmount`, mount flags, write-access helpers, mount creation helpers, and unmount/expiry utilities.
- Important symbols: `enum mount_flags`, `struct vfsmount`, `mnt_idmap()`, `mnt_want_write()`/`mnt_drop_write()`, `fc_mount()`, `vfs_kern_mount()`, `kern_mount()`, `kern_unmount()`, `do_mount()`.
- Integration role: filesystems, VFS mount code, and in-kernel pseudo-filesystem users depend on this rather than mount-internal structures.
- Risks/study notes: `mnt_idmap()` uses `READ_ONCE()` and documents pairing with `smp_store_release()` in idmapped mount setup, so there is an explicit memory-ordering contract. Flag sets mix user-visible policy bits and internal lifecycle bits.
