# Research: sources/bpf-next/fs/ceph/snap.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/ceph/snap.c`
Purpose: CephFS client-side snapshot realm management, snap-context construction, capsnap queuing/flushing, and snapid-to-anon-bdev caching. This is the core glue between MDS snapshot notifications and writeback correctness.
Key symbols: `ceph_snap_realm` lifecycle (`ceph_get/put/create/lookup/_destroy_snap_realm`), realm topology update (`adjust_snap_realm_parent`, `ceph_update_snap_trace`, `ceph_handle_snap`), context rebuild (`build_snap_context`, `rebuild_snap_realms`), inode snapshot capture (`ceph_queue_cap_snap`, `__ceph_finish_cap_snap`), and `ceph_snapid_map` LRU management. Locking is central: `snap_rwsem`, `snap_empty_lock`, per-realm `inodes_with_caps_lock`, per-inode `i_ceph_lock`, and `snap_flush_lock`.
Dependencies/integration: uses MDS message decoding, cap state from `super.h`/`mds_client.h`, snap-context helpers, writeback queueing, and monitor blocklisting on corrupt traces. It feeds `ceph_flush_snaps()` and inode cap-snap state used by later metadata flush paths.
Risks/study notes: heavy mixed locking/refcount logic, deferred destruction via empty lists, rebuild deferral when parent context is missing, and fail-safe fencing/blocklisting on corrupt trace decode. Study the split between realm topology updates and later dirty-realm cap-snap queueing, plus the special global snap realm refcount rule.
