# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi.h`
- Purpose: public HFI abstraction for the Venus driver: buffer/property/event structs, core/session ops, and state/event constants.
- Important symbols: `struct hfi_ops`, `struct hfi_core_ops`, `struct hfi_inst_ops`, `struct hfi_buffer_desc`, `struct hfi_frame_data`, `union hfi_get_property`, `EVT_*`, and core/session state constants (`CORE_INIT`, `INST_START`, etc.).
- Dependencies/integration: this header defines the software-side HFI ABI used by packet builders, message parsers, session helpers, and the transport backend.
- Risks/study notes: the API mixes synchronous semantics (via completions in `hfi.c`) with asynchronous callbacks (`buf_done`, `event_notify`, `flush_done`); understanding who owns each transition is essential before modifying session flow.
