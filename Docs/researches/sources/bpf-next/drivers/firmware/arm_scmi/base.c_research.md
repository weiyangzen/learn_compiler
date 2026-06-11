# Research: sources/bpf-next/drivers/firmware/arm_scmi/base.c

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/base.c`
- Purpose: SCMI Base protocol implementation, covering revision/vendor discovery, protocol enumeration, agent discovery, and Base error notification support.
- Important symbols/config: supported version `0x20001`; commands `BASE_DISCOVER_*`, `BASE_NOTIFY_ERRORS`; payload structs for attributes, agent discovery, and error notification; event setup via `base_events`, `base_event_ops`, `base_protocol_events`; registration via `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER`.
- Dependencies/integration: uses generic SCMI protocol/xfer interfaces from `scmi_protocol_handle`; fills `scmi_revision_info`; hooks into notification framework with custom report decoding for `SCMI_EVENT_BASE_ERROR_EVENT`.
- Risks: `BASE_DISCOVER_LIST_PROTOCOLS` parsing has defensive checks for truncated or malformed replies; variable-size Base error payload processing trusts `payld_sz` bounds and can expose firmware misbehavior quickly.
- Study notes: `scmi_base_protocol_init()` is the key flow: fetch attributes, vendor strings, impl version, implemented protocol list, then optionally enumerate agent names for debug logging.
