# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/fw.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/fw.rs`
- Purpose: generated-binding adapter and protocol-definition layer for GSP shared-memory formats, message functions, sequencer payload wrappers, heap sizing logic, WPR metadata construction, queue header types, and low-level queue pointer helpers.
- Important symbols: versioned bindings alias `r570_144`, `gsp_mem` pointer helpers with fences, `GSP_MSG_QUEUE_ELEMENT_SIZE_MAX`, `LibosParams`, `GspFwWprMeta`, enums `MsgFunction` and `SeqBufOpcode`, payload wrappers (`RegWritePayload`, etc.), `LibosMemoryRegionInitArgument`, `MsgqTxHeader`, `MsgqRxHeader`, `GspMsgElement`, `GspArgumentsCached/Padded`, `MessageQueueInitArguments`.
- Dependencies: generated firmware ABI bindings, `bitfield!` macro, `Cmdq`, `FbLayout`, `GspFirmware`.
- Integration role: ABI contract layer between Rust code and GSP firmware; many other modules depend on these wrappers rather than touching raw bindgen structs directly.
- Risks: tightly bound to firmware ABI version `r570_144`; updating firmware likely requires regenerating/adjusting many wrappers. Manual `unsafe impl AsBytes/FromBytes` rely on explicit-padding assumptions being kept true.
- Study notes: this is the best place to understand the host/GSP ABI surface: message framing, startup args, sequencer opcodes, and WPR metadata all meet here.
