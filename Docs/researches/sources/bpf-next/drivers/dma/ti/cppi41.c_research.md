# Research: sources/bpf-next/drivers/dma/ti/cppi41.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/cppi41.c`
Implements TI CPPI 4.1 DMAEngine support used mainly by USB on AM335x/DA8xx, including queue-manager descriptor allocation, scheduler setup, channel teardown, DT channel translation, and runtime/system PM. Central types are `cppi41_dd` (controller), `cppi41_channel`, `cppi41_desc`, and glue data (`chan_queues`, `cppi_glue_infos`) that encode platform-specific submit/completion queues. It depends on DMAEngine core, coherent DMA allocation, OF DMA/filter infrastructure, PM runtime autosuspend, and direct MMIO access to controller/scheduler/queue-manager blocks. Integration role: presents RX/TX DMA channels filtered by USB port/direction, builds host packet descriptors, pushes them into queue-manager queues, and completes transfers from completion-queue interrupts. Risks/study points: only one descriptor per SG element is effectively prepared with a comment noting future musb SG support, suspend/resume correctness relies on `pending` plus `chan_busy[]` bookkeeping, teardown logic is hardware-specific and retry-based, and the driver manually manages PM refs around outstanding descriptors.
