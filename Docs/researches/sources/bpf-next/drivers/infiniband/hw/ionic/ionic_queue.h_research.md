# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_queue.h

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_queue.h`
- Purpose: generic ring-buffer abstraction used by the `ionic` RDMA driver for device-shared queues and doorbells.
- Important symbols: `struct ionic_queue`; fullness/length helpers (`ionic_queue_empty`, `ionic_queue_full`, `ionic_queue_length`); pointer helpers (`ionic_queue_at_*`); index advancement (`ionic_queue_next`, `ionic_queue_produce`, `ionic_queue_consume`); doorbell helpers (`ionic_queue_dbell_init`, `ionic_queue_dbell_val`); color helper `ionic_color_wrap()`.
- Integration role: every queue user in the driver depends on these helpers for index math and pointer derivation. `ionic_datapath.c` uses them heavily in CQ/SQ/RQ paths.
- ABI/hardware relevance: `dbell` stores preformatted queue-identifying bits, and `IONIC_CQ_RING_ARM`/`IONIC_CQ_RING_SOL` expose special CQ arming doorbell semantics from `ionic_regs.h`.
- Risks: the comments explicitly say some helpers are only valid for “to-device queues,” but the same type is reused broadly; misuse of `prod` vs `cons` semantics on completion queues would be subtle.
- Study notes: understanding the reserved-hole queue model here is necessary for interpreting CQ credit accounting and `ionic_validate_cons()` in the datapath.
