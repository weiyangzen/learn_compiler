# Research: sources/bpf-next/fs/ceph/debugfs.c

Source group: `group-003553-fe65cad75877`
Grouped report: `Docs/researches/groups/group-003553-fe65cad75877_research.md`

## `sources/bpf-next/fs/ceph/debugfs.c`
Purpose: debugfs surface for CephFS client state under `CONFIG_DEBUG_FS`, exposing MDS map/session state, outstanding metadata requests, caps, client metrics, negotiated feature bits, and subvolume metrics.

Important symbols/configuration:
- `ceph_session_feature_table`: maps `CEPHFS_FEATURE_*` bits to readable names for `metric_features_show()`.
- `*_show()` seq-file producers:
  - `mdsmap_show()`: dumps epoch/root/max MDS/session timing and per-rank address/state.
  - `mdsc_show()`: iterates `mdsc->request_tree` and prints outstanding MDS requests, including paths/dentries.
  - `metrics_file_show()`, `metrics_latency_show()`, `metrics_size_show()`, `metrics_caps_show()`: expose inode/cap counters and aggregated latency/size stats from `struct ceph_client_metric`.
  - `caps_show()`: reservation state, per-inode caps via `ceph_iterate_session_caps()`, and cap waiters.
  - `mds_sessions_show()`, `status_show()`: client identity/session states/blocklist status.
  - `subvolume_metrics_show()`: last-sent snapshot, send counters, and pending unsent metrics.
  - `metric_features_show()`: reports whether metrics/subvolume metrics are effectively enabled based on `disable_send_metrics`, active metric session, and negotiated feature bits.
- `DEFINE_SHOW_ATTRIBUTE(...)` wires seq producers into file operations.
- `congestion_kb_get/set` and `congestion_kb_fops`: mutable mount tuning knob via debugfs.
- `ceph_fs_debugfs_init()`/`ceph_fs_debugfs_cleanup()`: create/remove files and the `metrics/` directory; no-op stubs when debugfs is disabled.

Dependencies:
- VFS/debugfs/seq_file helpers.
- Ceph client structures from `super.h`, `mds_client.h`, `metric.h`, `subvolume_metrics.h`.
- Feature/session/cap helpers such as `ceph_mds_state_name`, `ceph_cap_string`, `ceph_subvolume_metrics_dump`.

Integration role:
- Observability-only module for live kernel/client debugging.
- Bridges runtime MDS session state and per-client metrics to userspace inspection without affecting protocol behavior, except `writeback_congestion_kb` being writable.

Risks:
- Heavy debug reads can walk large trees/lists and take `mdsc->mutex`, session mutexes, spinlocks, and copy metric snapshots; low functional risk but possible diagnostic overhead.
- `metric_features_show()` snapshots `session_features` under `mdsc->mutex` then evaluates bits after unlock; suitable for debug output, not strict synchronization.
- `congestion_kb_set()` trusts `u64 -> int` narrowing.

Study notes:
- Good entry point for understanding which CephFS client internals are considered operationally important.
- Subvolume metric support is explicitly feature-gated by both mount/module state and negotiated MDS session bits.
