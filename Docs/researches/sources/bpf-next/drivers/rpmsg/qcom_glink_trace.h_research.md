# Research: sources/bpf-next/drivers/rpmsg/qcom_glink_trace.h

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/qcom_glink_trace.h`
- Purpose: tracepoint definitions for GLINK native protocol traffic.
- Important symbols: `TRACE_SYSTEM qcom_glink`; events for version exchange, open/close/open_ack/close_ack, intent lifecycle, tx data, read notifications, and signal updates. `trace_qcom_glink_*_{tx,rx}` macros wrap each event with a fixed direction boolean.
- Dependencies/integration: includes `linux/tracepoint.h` and `qcom_glink_native.h`; intended for inclusion by GLINK implementation files so `trace/define_trace.h` emits tracepoint code.
- Risks: several `TP_PROTO` arguments are `size_t` but stored as `u32`, so large values would truncate. Print formats often use `%d` for unsigned fields.
- Study notes: useful as a protocol map when reading `qcom_glink_native` users; the event names mirror on-wire commands closely.
