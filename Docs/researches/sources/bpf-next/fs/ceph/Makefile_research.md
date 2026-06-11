# Research: sources/bpf-next/fs/ceph/Makefile

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/ceph/Makefile`
- **Purpose:** Object list for the CephFS module.
- **Important symbols/config:** Base CephFS objects plus conditional `cache.o`, `acl.o`, and `crypto.o`.
- **Dependencies:** `CONFIG_CEPH_FSCACHE`, `CONFIG_CEPH_FS_POSIX_ACL`, `CONFIG_FS_ENCRYPTION`.
- **Integration role:** Confirms that cache support is a separate compilation unit and ACL support is optional rather than built into core inode handling.
- **Risks:** None in logic; useful as a subsystem map.
- **Study notes:** The presence of `cache.o` plus `NETFS_SUPPORT` indicates Ceph participates in the same FS-Cache/netfs framework consumed by CacheFiles.
