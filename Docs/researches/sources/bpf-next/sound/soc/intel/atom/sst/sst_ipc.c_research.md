# Research: sources/bpf-next/sound/soc/intel/atom/sst/sst_ipc.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/sst_ipc.c`
- Purpose: IPC queueing, block/wait management, interrupt acknowledgement, and reply/async-message decoding for the Merrifield-style SST mailbox protocol.
- Important symbols: `sst_create_block()`, `sst_wake_up_block()`, `sst_post_message_mrfld()`, `intel_sst_clear_intr_mrfld()`, `sst_process_reply_mrfld()`, and async handler `process_fw_async_msg()`.
- Dependencies: Uses internal queue/list primitives from `struct intel_sst_drv`, low-level shim accessors from `sst_pvt.c`, and message/header definitions from `sst-mfld-dsp.h`.
- Integration role: Sits between the IRQ thread and waiting callers. It serializes outgoing IPC onto hardware registers and turns incoming mailbox traffic into either wakeups for blocked callers or callbacks/notifications for streams and firmware-init handling.
- Risks: Sync post does a bounded busy-wait loop on the IPC busy bit; async handler trusts mailbox payload structure based on `cmd_id`; large-message response data is heap-copied and ownership is delicate. Logging of firmware async errors hex-dumps the same buffer repeatedly inside a loop.
- Study notes: Understand the two identifiers in play: IPC `msg_id` and per-call `drv_id`/private ID. `sst_wake_up_block()` matches on both, which is how synchronous command/reply pairing works.
