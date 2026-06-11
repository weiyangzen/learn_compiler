# Research: sources/bpf-next/fs/nfs/namespace.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/namespace.c`
Handles namespace-related mount crossing and automount expiry. Main symbols are `nfs_path()` for reconstructing server paths from dentries, `nfs_d_automount()` for creating submount contexts, `nfs_do_submount()`/`nfs_submount()` for cloning server state and mounting child filesystems, referral inode ops, and module parameter handling for `nfs_mountpoint_expiry_timeout`. Dependencies include VFS mount APIs, fs_context cloning, NFS server/client objects, `nfs_devname()` from `internal.h`, and delayed work. Integration role: bridges server-side mountpoints/referrals into client-side mount topology and keeps automounts expirable. Risks/study notes: `nfs_path()` is rename-lock/RCU sensitive and can return `-ENAMETOOLONG`; submount contexts inherit credentials, net namespace, selected superblock flags, and optionally block size; expiry is global via `nfs_automount_list`, so parameter changes reschedule shared delayed work.
