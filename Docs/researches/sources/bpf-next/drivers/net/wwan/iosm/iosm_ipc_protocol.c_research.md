# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol.c`
- Purpose: owns IPC message-ring request/response flow, protocol shared-memory allocation, PM wrapper calls, and suspend/resume host-sleep messaging.
- Important symbols: `ipc_protocol_msg_send`, `ipc_protocol_tq_msg_send`, `ipc_protocol_doorbell_trigger`, `ipc_protocol_suspend`, `ipc_protocol_resume`, `ipc_protocol_init`, `ipc_protocol_deinit`.
- Dependencies/integration: depends on protocol-ops helpers for ring prep/process, IMEM task queue for async send/remove, PM layer for sleep transitions, and MMIO for context-info publication.
- Risks: synchronous message send waits on completions with timeout and then manually clears `rsp_ring` references; timeout and response-race handling is subtle, especially if late completions arrive after local abandonment.
- Study notes: this is the control-plane counterpart to the data-plane MUX/pipe logic; follow shared-memory layout setup here before reading lower-level message-ring ops.
