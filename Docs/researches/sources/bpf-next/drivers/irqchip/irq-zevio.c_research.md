# Research: sources/bpf-next/drivers/irqchip/irq-zevio.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-zevio.c`
Purpose: TI-Nspire classic/LSI Zevio primary interrupt controller driver using generic-chip helpers. Key symbols are the global MMIO/domain pointers, `zevio_handle_irq()` draining `IO_STATUS`/`IO_CURRENT`, `zevio_init_irq_base()`, and generic-chip configuration around `IO_ENABLE`, `IO_DISABLE`, and `IO_RESET`. Dependencies are DT early init, ARM exception hook installation, and a single controller instance. Integration role: the driver initializes both IRQ and FIQ banks, but only creates a 32-line IRQ domain and installs itself as the CPU’s top-level handler. Risks/study notes: global singleton state prevents multi-instance use; ack is implemented by reading the reset register as required by hardware semantics.
