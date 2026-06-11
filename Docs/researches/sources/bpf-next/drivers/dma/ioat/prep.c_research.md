# Research: sources/bpf-next/drivers/dma/ioat/prep.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/ioat/prep.c`
- Purpose: descriptor-construction layer for memcpy, interrupt, XOR, PQ, and validation transactions.
- Important symbols/configuration: source-index mapping tables; `ioat_dma_prep_memcpy_lock`, `ioat_prep_xor*`, `ioat_prep_pq*`, `ioat_prep_interrupt_lock`; SED allocation via `ioat3_alloc_sed`; CB3.2/CB3.3 completion-write workaround logic.
- Dependencies/integration/risk/study notes: tightly coupled to `hw.h` descriptor layouts and `dma.c` ring locking/submission; integrates dmaengine prep APIs with hardware descriptors left locked until `tx_submit`; risks are source-count corner cases, continuation flags, extended descriptor bookkeeping, and SED allocation failures leaving the caller with no prepared transaction.
