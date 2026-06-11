# Research: sources/bpf-next/fs/ceph/super.h

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/ceph/super.h`
Purpose: main CephFS internal header defining mount flags, client/inode/cap/snapshot structures, helpers, and cross-file prototypes.
Key symbols: `ceph_mount_options`, `ceph_fs_client`, `ceph_inode_info`, `ceph_cap`, `ceph_cap_snap`, `ceph_snap_realm`, mount-state enums, mount-option bit macros, inode flag/work-bit macros, and a large set of helper inlines/prototypes.
Dependencies/integration: this is the type nexus for nearly all CephFS `.c` files; it bridges VFS, netfs, fscrypt, fscache, quota, cap, snap, and debugfs subsystems.
Risks/study notes: many correctness rules are implicit in comments: memcmp-safe prefix in `ceph_mount_options`, immutable `i_subvolume_id` once set, pending capsnap detection, reserved inode-number filtering, and lock expectations around caps/xattrs/snap realms. Study this file first before tracing CephFS codepaths.
