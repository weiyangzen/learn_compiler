# Research: sources/bpf-next/drivers/firmware/arm_scmi/protocols.h

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/protocols.h`
- Purpose: shared SCMI protocol/core header defining version helpers, common command IDs, transfer/message data structures, protocol registration metadata, iterator helpers, and fastchannel helper interfaces used by all protocol implementations.
- Important symbols: `PROTOCOL_REV_*` macros, `enum scmi_common_cmd`, `struct scmi_xfer` state/flag model (`SCMI_XFER_SENT_OK`, `SCMI_XFER_RESP_OK`, `SCMI_XFER_DRESP_OK`, raw/channel-set flags), `struct scmi_protocol_handle`, `struct scmi_proto_helpers_ops`, `struct scmi_xfer_ops`, `struct scmi_protocol`, and register/unregister macros for built-in protocols.
- Dependencies/integration/risk/study notes: tightly coupled to Linux kernel primitives (`completion`, `spinlock`, `refcount`, `static_key`-style transfer control via core ops) and to `linux/scmi_protocol.h`; the transfer lifecycle and refcount comments are central for understanding RX/TX races, delayed responses, raw mode, and why protocol code must only use `ph->xops`/`ph->hops` rather than forging messages directly.
