# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_trace_guc.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_trace_guc.h`
- Purpose: tracepoints for GuC communication transport and engine-activity telemetry.
- Important symbols: `xe_guc_ct_flow_control` for H2G/G2H ring occupancy, `xe_guc_ctb` for CTB message headers (`action`, `len`, head/tail), and `xe_guc_engine_activity` for activity metadata plus accumulated counters.
- Dependencies/integration: uses `xe_device_types`, GuC exec-queue types, and engine-activity types; intended for debugging GuC host/device communication pressure and interpreting sampled activity structures.
- Risks/study notes: event payloads are low-level transport snapshots, so users need GuC protocol knowledge to interpret `action` and queue pointers. `TP_printk()` strings include embedded newlines for multi-line activity dumps, which is unusual but deliberate for readability.
