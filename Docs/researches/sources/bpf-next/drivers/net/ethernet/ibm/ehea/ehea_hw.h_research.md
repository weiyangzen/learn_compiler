# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_hw.h

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_hw.h`
Low-level MMIO/EPA register layout and register access helpers for eHEA queue, CQ, EQ, and MR hardware resources.

- Purpose: defines the memory-mapped register block structs (`ehea_qptemm`, `ehea_cqtemm`, `ehea_eqtemm`, `ehea_mrmwmm`, `ehea_qpedmm`) and inline accessors.
- Important symbols: `QPTEMM_OFFSET`, `CQTEMM_OFFSET`, `EQTEMM_OFFSET`, `epa_load/store`, `ehea_update_sqa/rq1a/rq2a/rq3a`, `ehea_update_feca`, `ehea_reset_cq_n1`, `ehea_reset_cq_ep`.
- Dependencies: `EHEA_BMASK_*` helpers and queue/resource types from `ehea.h`; raw PowerPC IO accessors.
- Integration role: the doorbell/event-reset boundary between software queue bookkeeping and device-visible producer/consumer state.
- Risks: `ehea_update_rq3a()` uses `QPX_RQ1A_VALUE` and `ehea_update_rq1a()` uses `QPX_RQ3A_VALUE`; the naming suggests a likely swapped-mask bug or at least confusing coupling. Raw `__raw_readq/__raw_writeq` plus manual sync means ordering assumptions are architecture-sensitive.
- Study notes: the register structs are sparse and padded to fixed offsets, indicating they mirror hardware documentation rather than normal software data structures.
