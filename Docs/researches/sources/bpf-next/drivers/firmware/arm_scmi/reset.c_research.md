# Research: sources/bpf-next/drivers/firmware/arm_scmi/reset.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/reset.c`
- Purpose: SCMI Reset protocol implementation plus reset-issued notification handling.
- Important symbols: protocol version `0x30001`; commands `RESET_DOMAIN_ATTRIBUTES`, `RESET`, `RESET_NOTIFY`, `RESET_DOMAIN_NAME_GET`; domain cache structs `reset_dom_info`/`scmi_reset_info`; ops exposed through `scmi_reset_proto_ops`; notification plumbing via `reset_events`, `reset_event_ops`, `reset_protocol_events`.
- Dependencies/integration/risk/study notes: depends on `protocols.h` transfer/helper ops and `notify.h` event types. Integration centers on per-domain capability discovery, optional extended names for protocol v3+, and async reset support via `do_xfer_with_response()`. Risk: init loop ignores return values from `scmi_reset_domain_attributes_get()`, so partial domain metadata failure does not abort protocol init.
