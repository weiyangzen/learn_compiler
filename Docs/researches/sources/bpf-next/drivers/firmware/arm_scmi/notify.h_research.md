# Research: sources/bpf-next/drivers/firmware/arm_scmi/notify.h

Source group: `group-001289-2a5b3f2a34fd`
Grouped report: `Docs/researches/groups/group-001289-2a5b3f2a34fd_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/notify.h`
- Purpose: public internal header for SCMI notification support, defining event descriptors, per-protocol notification ops, and core entry points.
- Important symbols/configuration: `SCMI_PROTO_QUEUE_SZ` default queue size; `struct scmi_event` describes event payload/report sizing; `struct scmi_event_ops` is the protocol callback surface (`is_notify_supported`, `get_num_sources`, `set_notify_enabled`, `fill_custom_report`); `struct scmi_protocol_events` bundles one protocol’s event catalog.
- Dependencies: consumed by protocol implementations and `notify.c`; depends on `struct scmi_protocol_handle` and `struct scmi_handle` from shared SCMI headers.
- Integration role: protocols like PERF/POWER/POWERCAP declare static `scmi_event` arrays and `scmi_event_ops`, then pass a `scmi_protocol_events` block to the core during protocol init.
- Risks: max payload/report sizes are contract-critical; undersizing either breaks queueing or report formatting. `num_sources == 0` is only valid when `get_num_sources` is implemented.
- Study notes: this file is the minimal map for understanding how protocol-specific event code plugs into the generic notification engine.
