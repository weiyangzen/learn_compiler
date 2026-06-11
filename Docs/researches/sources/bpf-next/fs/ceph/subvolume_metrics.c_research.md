# Research: sources/bpf-next/fs/ceph/subvolume_metrics.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/ceph/subvolume_metrics.c`
Purpose: per-subvolume I/O metrics collection with in-memory RB-tree aggregation, snapshot export, and debugfs dumping.
Key symbols: private `ceph_subvol_metric_rb_entry`, tracker init/enable/clear/destroy, record path (`ceph_subvolume_metrics_record`, `ceph_subvolume_metrics_record_io`), snapshot extraction (`ceph_subvolume_metrics_snapshot`), dump path, and slab cache init/destroy. Concurrency is a single tracker spinlock plus `READ_ONCE`/atomic64 counters.
Dependencies/integration: tied to `ceph_mds_client` and `ceph_inode_info.i_subvolume_id`; uses `ktime` latency measurement, `seq_file` for debugfs, and cache setup from `super.c`.
Risks/study notes: recording is allocation-on-miss with retry to keep lock hold short; snapshotting does a count pass then copy/delete pass, so races are tolerated with a warning if entry count changes. `consume=true` both zeroes and erases entries, so snapshots are destructive by design.
