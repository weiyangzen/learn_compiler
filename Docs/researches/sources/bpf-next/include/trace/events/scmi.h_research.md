# Research: sources/bpf-next/include/trace/events/scmi.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/scmi.h`
- Purpose: traces SCMI fast-channel calls, transfer lifecycle, RX completion, and raw message payload dumps.
- Important symbols/configuration: `TRACE_SCMI_MAX_TAG_LEN` bounds the copied tag; events like `scmi_xfer_begin`, `scmi_xfer_response_wait`, `scmi_xfer_end`, and `scmi_msg_dump` encode transfer IDs, protocol/message IDs, sequence numbers, polling mode, inflight depth, status, and payload bytes via dynamic arrays.
- Dependencies/integration/risk/study notes: depends on SCMI message metadata conventions and trace helpers like `__print_hex_str`; integrates at transport/protocol boundary rather than per-device logic. Raw payload dumping is useful for ABI debugging but increases sensitivity to buffer length correctness and message confidentiality.
