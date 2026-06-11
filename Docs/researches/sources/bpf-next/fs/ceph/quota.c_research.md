# Research: sources/bpf-next/fs/ceph/quota.c

Source group: `group-003555-325b32734d05`
Grouped report: `Docs/researches/groups/group-003555-325b32734d05_research.md`

## `sources/bpf-next/fs/ceph/quota.c`
- Purpose: CephFS quota tracking and enforcement on the client side, including quota update handling from MDS, hidden quota-realm inode lookup/caching, and checks for max-files/max-bytes/statfs projection.
- Important symbols: `ceph_handle_quota()` updates inode quota/rstat fields from MDS messages; `lookup_quotarealm_inode()` and `find_quotarealm_inode()` manage a persistent cache of quota-realm inodes not visible from the mount root; `get_quota_realm()` walks snaprealm ancestry to find the relevant quota realm; `ceph_quota_is_max_files_exceeded()`, `ceph_quota_is_max_bytes_exceeded()`, `ceph_quota_is_max_bytes_approaching()`, and `ceph_quota_update_statfs()` are the main policy helpers.
- Dependencies: uses `mds_client.h` for `ceph_mds_client` state and `snap_rwsem`/quota realm caches, plus Ceph inode/snaprealm helpers from `super.h`.
- Integration role: bridges MDS-pushed quota state with VFS-side decisions about creates, writes, and statfs reporting. It relies on snaprealm hierarchy rather than only local inode fields.
- Risks: `get_quota_realm()` may temporarily drop `snap_rwsem` for hidden-inode lookup and restart, so callers must honor the retry semantics carefully. Hidden-inode lookup failures are cached with a timeout, which avoids churn but can delay visibility of newly reachable quota realms.
- Study notes: the key mental model is “quota follows snaprealm ancestry”. Read `ceph_has_realms_with_quotas()` first, then `get_quota_realm()`, then the three public quota-check helpers.
