# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_ipc.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ipc.c`
- Purpose: shared-memory IPC transport between host driver and firmware, including TX buffer allocation, RX dispatch, synchronous/asynchronous consumer model, timeout handling, and recovery escalation.
- Important symbols: `struct ivpu_ipc_tx_buf`, `ivpu_ipc_consumer_add/del()`, `ivpu_ipc_send()`, `ivpu_ipc_receive()`, `ivpu_ipc_send_receive[_internal]()`, `ivpu_ipc_irq_handler()`, `ivpu_ipc_irq_work_fn()`, `ivpu_ipc_init()/enable()/disable()/reset()`.
- Dependencies/integration: uses global BOs for TX/RX rings, a `gen_pool` for TX suballocation, IPC register access via `ivpu_hw`, runtime PM wrappers, JSM message ABI, and recovery via `ivpu_pm_trigger_recovery()`.
- Risks/study notes: RX handler must drain the hardware FIFO fully to re-arm interrupts. Matching is by channel and, for JSM, `request_id`. Sync timeouts trigger a heartbeat query before scheduling recovery, which is a notable failure-diagnosis strategy.
