# Research: sources/bpf-next/drivers/accel/habanalabs/common/hw_queue.c

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/hw_queue.c`
- Purpose: owns hardware queue bookkeeping, queue memory setup/teardown, BD submission, CS/job scheduling, and sync-stream signal/wait initialization.
- Important symbols/config: pointer math helpers `hl_hw_queue_add_ptr`, `queue_free_slots`; submission primitive `hl_hw_queue_submit_bd`; per-queue sanity checks for `QUEUE_TYPE_EXT/INT/HW`; scheduling functions `ext_queue_schedule_job`, `int_queue_schedule_job`, `hw_queue_schedule_job`; queue lifecycle `hl_hw_queues_create/destroy/reset`.
- Dependencies: ASIC queue callbacks (`ring_doorbell`, `pqe_write`, `add_end_of_cb_packets`, `gen_signal_cb`, `gen_wait_cb`, queue locks), completion queues, CS/job objects, sync-stream SOB/monitor metadata, and staged-CS machinery.
- Integration role: this is the execution datapath between validated command submissions and hardware-visible queue entries. It also wires completion semantics by populating CQ state and shadow queues.
- Risks: CQ reservation unwind in `unroll_cq_resv` uses `completion_queue[i]` while reservation used `completion_queue[q->cq_id]`; if queue index and CQ index ever diverge, rollback can hit the wrong CQ counter. Signal/wait and staged-CS handling depend on tight lock/refcount ordering and are easy places for latent race bugs.
- Study notes: read this together with IRQ completion handling. The main flow is “sanity check and reserve” -> “special CS prep” -> “shadow bookkeeping” -> “write BD / ring doorbell”.
