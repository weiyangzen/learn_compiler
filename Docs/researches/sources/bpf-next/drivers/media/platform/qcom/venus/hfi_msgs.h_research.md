# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_msgs.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_msgs.h`
- Purpose: protocol header for firmware-to-host HFI message IDs and wire-format packet structs used by the Venus core and session message parser.
- Important symbols: `HFI_MSG_*` constants split into system/session/event classes; picture type flags like `HFI_PICTURE_I/P/B/IDR`; many packet layouts with flexible-array tails such as `hfi_msg_event_notify_pkt`, `hfi_msg_session_fbd_compressed_pkt`, `hfi_msg_session_property_info_pkt`.
- Dependencies: relies on `struct hfi_pkt_hdr`, `struct hfi_session_hdr_pkt`, `u32/u8`, and `struct venus_core` defined elsewhere; packet layout correctness is ABI-critical.
- Integration role: consumed by interrupt/message handling in `hfi_venus.c` and by `hfi_process_msg_packet()` implementations; function declarations expose the top-level message processing entry points.
- Risks and study notes: many packets contain variable payloads (`data[]`, `msg_data[]`, `buffer_info[]`), so callers must trust size fields from firmware; field ordering and exact widths are hardware ABI, so any change is compatibility-sensitive.
