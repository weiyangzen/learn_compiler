# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/hdcp_msg_types.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/hdcp_msg_types.h`
Purpose: typed representation of HDCP protocol message IDs, versions, link selection, and per-message buffers.

Important symbols/configuration: `enum hdcp_message_id` covers HDCP 1.4, HDCP 2.2, and PS175 chip commands; `struct hdcp_protection_message` carries version, DVI-link selector, message ID, length, retry budget, payload pointer, and status.

Dependencies/integration: likely used by HDCP DDC/PSP code to standardize message dispatch and logging.

Risks: payload ownership/lifetime is external (`uint8_t *data`); enum includes protocol-specific IDs from multiple transports in one namespace.

Study notes: this is a protocol message catalog, not the state machine itself.
