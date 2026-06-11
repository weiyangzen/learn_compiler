# Research: sources/bpf-next/fs/ceph/metric.c

Source group: `group-003555-325b32734d05`
Grouped report: `Docs/researches/groups/group-003555-325b32734d05_research.md`

## `sources/bpf-next/fs/ceph/metric.c`
- Purpose: collect and periodically send client-side CephFS metrics to an MDS session, including caps, lease hits/misses, latency summaries, IO sizes, opened inode/file counts, and optional per-subvolume metrics.
- Important symbols: `ceph_mdsc_send_metrics()` builds `CEPH_MSG_CLIENT_METRICS`; `metric_delayed_work()` chooses/refreshes a session and reschedules transmission; `ceph_metric_init()` / `ceph_metric_destroy()` manage counters and delayed work; `ceph_update_metrics()` maintains online totals/min/max/mean/variance-ish latency data.
- Protocol/configuration: gated by global `disable_send_metrics` and by MDS feature bits checked in `mds_client.c` and locally (`CEPHFS_FEATURE_METRIC_COLLECT`, `CEPHFS_FEATURE_SUBVOLUME_METRICS`). Subvolume metrics use nested Ceph encoding blocks and a custom wire struct with 32-bit clamping for op counts.
- Dependencies: uses `metric.h` wire/data structures, `mds_client.h` session lookup/state checks, Ceph encode helpers, per-cpu counters, and the separate subvolume metrics tracker APIs.
- Integration role: hooks into `ceph_metric_bind_session()` and delayed scheduling from the metadata client; it is operational telemetry piggybacking on the MDS session layer.
- Risks: message layout is manually serialized, including a special-case subvolume metric item that omits the normal `ceph_metric_header`; any server/client mismatch here is protocol-fragile. Session selection intentionally avoids MDSs lacking required feature support, so telemetry silently degrades to no-op if no suitable session exists.
- Study notes: inspect `ceph_mdsc_send_metrics()` alongside `encode_metric_spec()` in `mds_client.c`; one advertises supported metric types, the other emits the corresponding payloads.
