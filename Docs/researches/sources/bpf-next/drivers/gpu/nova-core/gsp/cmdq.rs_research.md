# Research: sources/bpf-next/drivers/gpu/nova-core/gsp/cmdq.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/gsp/cmdq.rs`
- Purpose: implements the shared-memory command/message queue transport between host driver and GSP, including command allocation, framing, checksums, sequencing, splitting support hookup, and reply dispatch.
- Important symbols: traits `CommandToGsp` and `MessageFromGsp`, `NoReply`, queue structs `MsgqData`, `Msgq`, `GspMem`, wrapper `DmaGspMem`, `Cmdq`, `CmdqInner`, `GspCommand`, `GspMessage`, `MSGQ_NUM_PAGES`.
- Dependencies: coherent DMA shared memory, `GspMsgElement`/queue header types from `gsp/fw.rs`, `SBufferIter`, mutexes, polling, BAR0 notify register.
- Integration role: transport backbone for all runtime RPCs and init notifications between CPU and GSP.
- Risks: correctness depends on ring-buffer ownership invariants and exact pointer math. Mismatched payload initialization, bad checksums, or alignment issues become `EIO`. Queue is serialized by a mutex across send/receive cycles, which simplifies ordering but can bottleneck or stall if replies are delayed.
- Study notes: read in layers: queue-memory ownership, message framing/checksum, then higher-level `send_command`/`receive_msg`.
