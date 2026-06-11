# Research: sources/bpf-next/fs/ceph/subvolume_metrics.h

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/ceph/subvolume_metrics.h`
Purpose: public interface and data model for Ceph subvolume I/O metrics.
Key symbols: `ceph_subvol_metric_snapshot`, `ceph_subvolume_metrics_tracker`, enable/record/snapshot/dump APIs, `ceph_subvolume_metrics_record_io`, and inline `ceph_subvolume_metrics_enabled`.
Dependencies/integration: requires `rb_root_cached`, `spinlock_t`, `ktime_t`, `atomic64_t`, and forward declarations for Ceph MDS/inode types; included by `super.c` and metric producers.
Risks/study notes: comments define semantics clearly, especially cumulative debug counters versus per-snapshot data. `enabled` is intentionally lockless-readable, so callers must not assume stronger synchronization than `READ_ONCE`.
