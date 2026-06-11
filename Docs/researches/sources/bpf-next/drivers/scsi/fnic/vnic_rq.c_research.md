# Research: sources/bpf-next/drivers/scsi/fnic/vnic_rq.c

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/vnic_rq.c`
Purpose: receive-queue implementation managing descriptor-ring DMA memory plus a software linked list of per-descriptor buffers. Important symbols: internal `vnic_rq_alloc_bufs()`, lifecycle (`vnic_rq_alloc/free()`), hardware programming (`vnic_rq_init()`), state access (`vnic_rq_error_status()`), enable/disable with polling, and `vnic_rq_clean()` for reclaim/reset. Dependencies/integration: uses resource lookup and ring allocation from `vnic_dev`, register layout/helpers from `vnic_rq.h`, and completion queue linkage through `cq_index`. Risks/study notes: buffer metadata is block-allocated and threaded into a circular list; disable waits only ~100 microseconds total; clean/reset logic re-syncs software pointers from hardware `fetch_index`, so stale hardware state matters.
