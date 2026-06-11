# Research: sources/bpf-next/init/do_mounts.c

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/init/do_mounts.c`
- Purpose: early root-filesystem selection and mounting logic, including block, NFS, CIFS, and nodev roots, plus pivot to the final root.
- Important symbols: globals `root_mountflags`, `ROOT_DEV`, boot-param handlers for `ro/rw/root=/rootwait/rootflags/rootfstype/rootdelay`, helpers `do_mount_root`, `mount_root_generic`, `mount_nfs_root`, `mount_cifs_root`, `mount_nodev_root`, `mount_block_root`, `wait_for_root`, `parse_root_device`, `prepare_namespace`, `init_rootfs`, and `rootfs_fs_type`.
- Dependencies/integration: uses init syscalls (`init_mount`, `init_chdir`, `init_pivot_root`, `init_umount`), device probing, MD autodetect, initrd support, and filesystem type enumeration.
- Risks: root wait can be indefinite (`-1`) or timeout-based; bad `root=` with `rootwait` disables waiting. `mount_root_generic()` retries read-only after writeable failure and panics with filesystem/partition diagnostics when all candidates fail.
- Study notes: `rootfs` can become `tmpfs` only under narrow conditions in `init_rootfs()`, otherwise `ramfs`; that decision affects earliest userspace environment.
