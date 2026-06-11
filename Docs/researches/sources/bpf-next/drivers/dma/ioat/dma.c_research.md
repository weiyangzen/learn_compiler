# Research: sources/bpf-next/drivers/dma/ioat/dma.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/ioat/dma.c`
- Purpose: core I/OAT runtime path for interrupts, ring submission, cleanup, timer recovery, and hardware reset/error handling for Intel PCI DMA channels.
- Important symbols/configuration: module params `completion_timeout` and `idle_timeout`; interrupt entrypoints `ioat_dma_do_interrupt*`; submission path `ioat_issue_pending`, `ioat_tx_submit_unlock`; ring management `ioat_alloc_ring`; recovery paths `ioat_cleanup`, `ioat_timer_event`, `ioat_eh`, `ioat_reset_hw`.
- Dependencies/integration/risk/study notes: depends on `dma.h`/`registers.h`/`hw.h`, PCI/MSI-X, dmaengine cookie/callback helpers, timers, tasklets, coherent DMA memory; integrates with `prep.c` producers and `init.c` setup; highest-risk areas are head/issued/tail concurrency, timer/tasklet ordering, hardware-version quirks, and multiple `BUG()/WARN()` assertions on unexpected completion/error state.
