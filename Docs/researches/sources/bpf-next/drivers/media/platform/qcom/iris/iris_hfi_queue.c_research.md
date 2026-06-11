# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_queue.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_queue.c`
- Purpose: shared-memory ring queue implementation between host and firmware, including allocation/setup of queue tables and SFR memory.
- Important symbols/config: `iris_hfi_queue_write()` / `read()` implement wraparound packet I/O with memory barriers; `iris_hfi_queue_cmd_write()` adds runtime PM and core locking; `iris_hfi_queues_init()` allocates queue table and SFR DMA memory and seeds queue headers.
- Dependencies/integration: tied to `iris_core` queue fields, VPU interrupt raise/clear flow, and HFI response handlers consuming message/debug queues.
- Risks/study notes: queue fullness check uses byte-space math on indices stored in dwords; packet sizes larger than `IFACEQ_CORE_PKT_SIZE` are treated as bad messages and skipped to `write_idx`; all command writes require core state not being `ERROR/DEINIT`.
