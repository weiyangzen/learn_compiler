# Research: sources/bpf-next/fs/btrfs/qgroup.h

Source group: `group-003539-f256e520b5e1`
Grouped report: `Docs/researches/groups/group-003539-f256e520b5e1_research.md`

## `sources/bpf-next/fs/btrfs/qgroup.h`
- Purpose: public data model and API surface for qgroups.
- Important symbols: runtime flags for rescan/accounting suppression; `BTRFS_QGROUP_DROP_SUBTREE_THRES_DEFAULT`; core structs `btrfs_qgroup_extent_record`, `btrfs_qgroup_swapped_block`, `btrfs_qgroup_rsv`, `btrfs_qgroup`, `btrfs_qgroup_list`, and `btrfs_squota_delta`; reservation-type enum `btrfs_qgroup_rsv_type`; mode enum `btrfs_qgroup_mode`.
- Data-model notes: `struct btrfs_qgroup` combines usage counters, limit fields, per-type reservations, relation lists, dirty/iterator state, transient refcount fields for accounting passes, and a sysfs kobject. `struct btrfs_qgroup_extent_record` stores delayed-ref accounting metadata, especially `old_roots` and deferred data-reservation release.
- Integration role: declares all user-visible qgroup entry points for enable/disable, relation management, accounting, rescan, reservations, subtree swap tracking, and simple-quota deltas.
- Dependencies/config: includes kernel containers/locking types and `uapi/linux/btrfs_tree.h`; some APIs are test-gated by `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`.
- Risks/study notes: comments here are valuable design documentation, especially the three-phase model (reserve/trace/account) and the delayed subtree-tracing optimization used by balance.
