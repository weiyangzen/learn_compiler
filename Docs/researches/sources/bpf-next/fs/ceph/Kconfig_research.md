# Research: sources/bpf-next/fs/ceph/Kconfig

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/ceph/Kconfig`
- **Purpose:** Build-time options for CephFS and optional features.
- **Important symbols/config:** `CEPH_FS` main filesystem option; `CEPH_FSCACHE` enables persistent read-only local caching through FS-Cache; `CEPH_FS_POSIX_ACL` enables POSIX ACL support; `CEPH_FS_SECURITY_LABEL` enables security label xattrs.
- **Dependencies:** `CEPH_FS` depends on `INET`; selects `CEPH_LIB`, `NETFS_SUPPORT`, and optionally `FS_ENCRYPTION_ALGS`. `CEPH_FSCACHE` requires compatible built-in/module pairing with `FSCACHE`.
- **Integration role:** Controls whether Ceph builds its cache integration object (`cache.o`) and ACL code (`acl.o`), directly tying Ceph to the cachefiles/netfs stack above.
- **Risks:** `CEPH_FSCACHE` dependency expression is precise; mixed built-in/module combinations are constrained.
- **Study notes:** Cross-check with `fs/ceph/Makefile` and `acl.c` for concrete feature surfaces.
