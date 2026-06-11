# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_doorbell.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_doorbell.c`
Purpose: user access region (UAR) index allocation and release. It maintains a bitmap-backed ID table for doorbell pages.

Important symbols: `pvrdma_uar_table_init()`, `pvrdma_uar_table_cleanup()`, `pvrdma_uar_alloc()`, `pvrdma_uar_free()`, and `struct pvrdma_id_table`. The implementation reserves UAR index 0 for the device.

Dependencies/integration: uses device capability `max_uar` and PCI BAR2 start address to compute a per-context PFN. User contexts obtain a UAR through this file and then expose it via `mmap`.

Risks/study notes: `max_uar` must be a power of two or initialization fails. The `top`/`last` rotation logic is subtle and is worth checking if ID reuse or starvation bugs are suspected.
