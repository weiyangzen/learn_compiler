# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_cldma.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_hif_cldma.c`
- Purpose: higher-level CLDMA host interface implementation for T7xx control traffic, including descriptor-ring allocation, IRQ/workqueue handling, PM integration, TX send API, RX refill, and suspend/resume choreography.
- Important symbols: `struct cldma_queue` rings are built from `struct cldma_request`/`struct cldma_gpd`; `t7xx_cldma_late_init()` allocates DMA pools and TX/RX rings; `t7xx_cldma_send_skb()` is the main TX submission path; `t7xx_cldma_irq_work_cb()` dispatches CLDMA L2 interrupts into per-queue workqueues.
- Dependencies/integration: sits on top of `t7xx_cldma.c` MMIO helpers, T7xx PCIe PM APIs (`t7xx_pci_disable_sleep()`, PM entities), port-proxy RX callbacks, PCIe interrupt registration arrays, and workqueue-based bottom halves.
- Risks/study notes: heavy concurrency surface across `cldma_lock`, per-ring `ring_lock`, waitqueues, runtime PM, and modem sleep-disable completions. Queue start/resume logic handles powered-off hardware by reinitializing CLDMA start addresses on demand.
