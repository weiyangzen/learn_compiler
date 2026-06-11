# Research: sources/bpf-next/fs/ceph/metric.h

Source group: `group-003555-325b32734d05`
Grouped report: `Docs/researches/groups/group-003555-325b32734d05_research.md`

## `sources/bpf-next/fs/ceph/metric.h`
- Purpose: definitions for client metric types, on-wire metric record layouts, in-memory aggregation state, and inline update/scheduling helpers.
- Important symbols: `enum ceph_metric_type` and `CEPHFS_METRIC_SPEC_CLIENT_SUPPORTED` define advertised metric bits; `struct ceph_metric_header` and the packed metric record structs define the wire ABI; `struct ceph_client_metric` is the top-level accumulator shared with `mds_client`.
- Configuration/protocol surface: `CLIENT_METRIC_TYPE_SUBVOLUME_METRICS` extends the metric space and is included in the supported bitset. `metric_schedule_delayed()` respects `disable_send_metrics`.
- Dependencies: uses Ceph base types, percpu counters, `ktime_t`, and forward references to `struct ceph_mds_session`.
- Integration role: shared contract between metrics producer code and the MDS session layer. The packed structs are ABI-relevant and must stay synchronized with MDS expectations.
- Risks: the supported-metric macro includes both individual metric constants and `CLIENT_METRIC_TYPE_MAX`; the bitset encoding logic in `mds_client.c` assumes the highest value is last. Any reordering or wire-struct change is protocol-sensitive.
- Study notes: read this before `metric.c`; it cleanly separates the wire-format obligations from the aggregation logic.
