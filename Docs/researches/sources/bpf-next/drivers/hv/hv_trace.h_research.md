# Research: sources/bpf-next/drivers/hv/hv_trace.h

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_trace.h`
- Purpose: tracepoint schema for VMBus protocol traffic and channel events, covering offers, rescinds, open/GPADL/version/modify responses, outbound requests, and channel scheduling/event notifications.
- Key symbols/config: event classes `vmbus_hdr_msg` and `vmbus_channel`; concrete events such as `vmbus_onoffer`, `vmbus_onopen_result`, `vmbus_negotiate_version`, `vmbus_send_modifychannel`, `vmbus_on_event`; uses `export_guid()` and prints relids, GUIDs, status codes, target VPs, etc.
- Dependencies/integration/risk/study notes: consumed throughout the Hyper-V VMBus code via `trace_*` calls; useful study anchor for runtime observability because it mirrors the protocol/control flow visible in `channel_mgmt.c` and `connection.c`.
