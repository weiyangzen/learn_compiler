# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_doorbell.h

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_doorbell.h`
- Purpose: architecture-sensitive helpers for 64-bit doorbell MMIO writes and host-memory doorbell-record updates.
- Important symbols: doorbell offsets (`MTHCA_*_DOORBELL`), `MTHCA_DECLARE_DOORBELL_LOCK`, `mthca_write64_raw()`, `mthca_write64()`, `mthca_write_db_rec()`.
- Dependencies: `BITS_PER_LONG`, endianness helpers, optional spinlock use on 32-bit systems.
- Integration role: abstracts the hardware requirement for atomic 64-bit doorbell programming used by CQ/EQ/QP paths.
- Risks: 64-bit path assumes atomic `writeq` semantics; 32-bit path relies on a lock to serialize split writes; ordering is subtle and intentionally differs between MMIO and DB-record writes.
- Study notes: host-memory DB record writes on 32-bit issue `wmb()` between halves, while 64-bit simply stores the whole `u64`.
