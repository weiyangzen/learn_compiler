# Research: sources/bpf-next/arch/sparc/kernel/ebus.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/ebus.c`
Purpose: EBUS DMA helper library for programming and servicing EBDMA engines. Important symbols: CSR bit definitions, `__ebus_dma_reset()`, `ebus_dma_register()`, `ebus_dma_irq_enable()`, `ebus_dma_request()`, `ebus_dma_prepare()`, `ebus_dma_enable()`. Dependencies: `struct ebus_dma_info` contract from `<asm/ebus_dma.h>`, MMIO accessors, Linux IRQ API. Integration role: validates channel setup, initializes CSR policy, optionally owns the IRQ handler, and exposes a small exported API for EBUS clients. Risks/study notes: callbacks execute from IRQ context; register programming assumes caller-managed DMA memory correctness; `request_irq()`/`free_irq()` ownership is conditional on flags and easy to misuse if client state is inconsistent.
