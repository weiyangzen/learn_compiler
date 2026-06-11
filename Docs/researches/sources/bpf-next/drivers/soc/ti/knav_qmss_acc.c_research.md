# Research: sources/bpf-next/drivers/soc/ti/knav_qmss_acc.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/knav_qmss_acc.c`
- Purpose: implements accumulator-backed queue ranges for QMSS, including PDSP command programming, DMA-backed accumulator lists, IRQ handling, and range ops.
- Important symbols: `knav_init_acc_range()`, `knav_acc_int_handler()`, `knav_acc_start()/stop()`, `knav_range_setup_acc_irq()`, `knav_acc_range_ops`.
- Dependencies/integration: plugs into `struct knav_range_ops`; depends on PDSPs discovered/started elsewhere, DMA-mapped list buffers, per-range IRQ topology, and `knav_queue_notify()`.
- Risks: multi-queue mode is tightly constrained (`queue_base` alignment, max 32 queues); descriptor buffering is bounded by `ACC_DESCS_MAX`; IRQ request/free is driven by open-mask transitions and is sensitive to correct open/close balancing.
- Study notes: the accumulator IRQ handler converts DMA-populated list entries into per-queue software rings (`inst->descs`), then signals queue notifiers via `knav_queue_notify()`.
