# Research: sources/bpf-next/drivers/scsi/fnic/vnic_wq.c

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_wq.c`
Purpose: work-queue implementation for transmit/command descriptor rings, including the special devcmd2 WQ path. Important symbols: control lookup/allocation helpers, `vnic_wq_alloc_bufs()`, lifecycle (`vnic_wq_alloc/free()`), `vnic_wq_devcmd2_alloc()`, initialization (`vnic_wq_init_start()`, `vnic_wq_init()`), enable/disable, and `vnic_wq_clean()`. Dependencies/integration: built on `vnic_dev` ring helpers and `vnic_wq.h`; devcmd2 setup in `vnic_dev.c` depends on the specialized allocation/init path here. Risks/study notes: unlike `vnic_rq`, `vnic_wq_init_start()` assumes `wq->bufs` exists; that is fine for normal WQs but worth checking for the devcmd2 path because `vnic_wq_devcmd2_alloc()` allocates only the ring, not software buffer blocks.
