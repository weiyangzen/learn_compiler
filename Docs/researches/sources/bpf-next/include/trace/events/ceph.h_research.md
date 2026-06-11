# Research: sources/bpf-next/include/trace/events/ceph.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/ceph.h`
- Purpose: Ceph filesystem tracepoints for MDS client request submission/suspend/resume/send/complete and cap handling.
- Important symbols/configuration: `ceph_mdsc_suspend_reason` enum is generated from the `ceph_mdsc_suspend_reasons` macro, exported with `TRACE_DEFINE_ENUM`, then remapped for printing; request events consistently log request TID/op, with optional inode-derived `ino/snap`.
- Dependencies: `linux/tracepoint.h`; trace bodies rely on Ceph types/helpers such as `struct ceph_mds_request`, `struct ceph_mds_session`, `ceph_mds_op_name()`, `ceph_cap_op_name()`, `ceph_ino()`, `ceph_snap()`.
- Integration role: instruments the MDS request state machine and capability message handling, which are critical for diagnosing latency, suspension reasons, and per-MDS routing.
- Risks: the include guard helper macro name is `__NETFS_DECLARE_TRACE_ENUMS_ONCE_ONLY`, which is notable because it is broader than Ceph-specific naming. Consumers should also note that `mds` is `-1` when no session is available.
- Study notes: the file is intentionally small and request-centric; latency is captured as `r_end_latency - r_start_latency`, so callers must maintain those timestamps correctly.
