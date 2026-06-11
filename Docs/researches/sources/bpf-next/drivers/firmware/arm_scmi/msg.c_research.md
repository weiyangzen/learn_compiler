# Research: sources/bpf-next/drivers/firmware/arm_scmi/msg.c

Source group: `group-001289-2a5b3f2a34fd`
Grouped report: `Docs/researches/groups/group-001289-2a5b3f2a34fd_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/msg.c`
- Purpose: SCMI message-passing transport payload adapter. It translates between core `scmi_xfer` buffers and the message-based SDU layout.
- Important symbols/configuration: `struct scmi_msg_payld` defines on-wire layout (`msg_header` + payload). `scmi_msg_ops` supplies `tx_prepare`, command/response size computation, header readback, and payload extraction.
- Dependencies: only `common.h` plus endian helpers/memcpy; it plugs into `scmi_trans_core_ops.msg` via `scmi_message_operations_get()`.
- Integration role: transports that use mailbox/message SDUs call these helpers to format commands and parse replies/notifications consistently with SCMI’s little-endian wire format.
- Risks: response parsing assumes the first response payload word is the SCMI status; truncation handling is defensive but silent beyond shortening `xfer->rx.len`; correctness depends on transport passing an accurate SDU length.
- Study notes: the key distinction is `msg_fetch_response()` consuming `status + payload`, while `msg_fetch_notification()` consumes only payload after the header.
