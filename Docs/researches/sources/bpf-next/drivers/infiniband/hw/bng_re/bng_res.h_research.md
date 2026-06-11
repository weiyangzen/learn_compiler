# Research: sources/bpf-next/drivers/infiniband/hw/bng_re/bng_res.h

Source group: `group-001971-a737a52e5ce0`
Grouped report: `Docs/researches/groups/group-001971-a737a52e5ce0_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_res.h`
Purpose: shared resource-layout header for doorbells, chip context, PBL/HWQ structures, stats DMA, and helper macros/inlines.

Important symbols/configuration: queue math macros `HWQ_CMP`, `HWQ_FREE_SLOTS`; PBL sizing constants `MAX_PBL_LVL_*`; doorbell encoding constants and `BNG_RE_INIT_DBHDR`; structs `bng_re_reg_desc`, `bng_re_db_info`, `bng_re_chip_ctx`, `bng_re_pbl`, `bng_re_sg_info`, `bng_re_hwq_attr`, `bng_re_hwq`, `bng_re_stats`, `bng_re_res`; helper inlines `bng_re_get_qe`, `bng_re_ring_db`, `bng_re_ring_nq_db`, `bng_re_hwq_incr_cons`.

Dependencies: RoCE HSI constants for doorbell formats and capability flags.

Integration role: foundational internal ABI for the driver. Firmware transport and device init both depend on these structures to describe DMA-backed queues, doorbells, and per-device chip attributes.

Risks: `HWQ_FREE_SLOTS` assumes power-of-two queue sizing and correct producer/consumer discipline; `bng_re_get_qe()` does raw pointer arithmetic against `void *` page bases, so correctness depends on queue initialization invariants; doorbell epoch/toggle tracking is easy to misuse.

Study notes: this header is the best entry point for understanding the driver’s internal memory model. Read macros first, then `struct bng_re_hwq`, then see how `bng_res.c` populates it and how `bng_fw.c` consumes it.
