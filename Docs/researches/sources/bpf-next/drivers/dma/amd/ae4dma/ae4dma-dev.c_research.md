# Research: sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma-dev.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma-dev.c`
- Purpose: AE4 core queue bring-up and completion handling; `ae4_core_init()` programs queue count, allocates coherent rings, requests per-queue IRQs, creates ordered workqueues, and then registers the shared PTDMA DMAengine/debugfs layer.
- Dependencies/integration: centered on `struct ae4_cmd_queue`/`pt_cmd_queue` from `ae4dma.h`, with per-queue delayed work in `ae4_pending_work()` and ISR `ae4_core_irq_handler()` feeding wakeups into the software completion loop. Risks/study notes: `max_hw_q` is module-configurable but not visibly capped against `MAX_AE4_HW_QUEUES`, the worker is an infinite wait loop living inside delayed work, and initialization of fields like `cmd_lock`, counters, and back-pointers is not visible here and should be verified elsewhere.
