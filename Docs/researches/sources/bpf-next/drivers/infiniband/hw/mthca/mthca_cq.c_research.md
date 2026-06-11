# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cq.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_cq.c`
- Purpose: completion queue creation, destruction, polling, resize support, event dispatch, and CQ doorbell programming.
- Important symbols: packed `struct mthca_cq_context`, CQE/error-CQE layouts, status/syndrome enums, `mthca_poll_cq()`, `mthca_cq_clean()`, `mthca_init_cq()`, `mthca_free_cq()`, `mthca_tavor_arm_cq()`, `mthca_arbel_arm_cq()`.
- Dependencies: `mthca_cmd.h`, `mthca_memfree.h`, allocator/buffer helpers from `mthca_dev.h`, QP/SRQ tables for WR-ID lookup and WQE reclamation.
- Integration role: bridges device CQE format to RDMA core `ib_wc`, manages hardware CQ context objects, and coordinates CQ ownership bits and consumer indices.
- Risks: polling logic depends on owner bits and memory barriers; error CQE handling on non-MemFree devices may rewrite CQEs instead of freeing them immediately; resize flow swaps buffers only after old CQ empties.
- Study notes: `mthca_poll_one()` caches the current QP pointer across CQEs to reduce table lookups; send vs recv decoding differs for normal vs error CQEs; Tavor and Arbel use different CI update/arming mechanisms.
