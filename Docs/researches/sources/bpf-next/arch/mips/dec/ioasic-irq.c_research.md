# Research: sources/bpf-next/arch/mips/dec/ioasic-irq.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/ioasic-irq.c`
Purpose: defines DEC I/O ASIC IRQ chips and per-line handler selection. Key symbols: `ioasic_irq_base`, `unmask_ioasic_irq`, `mask_ioasic_irq`, `ack_ioasic_irq`, `clear_ioasic_dma_irq`, `IO_IRQ_DMA_INFO`, `init_ioasic_irqs()`. Dependencies/integration: uses `ioasic_read/write()`, `IO_REG_SIMR/SIR`, Linux `irq_chip` + `irq_set_chip_and_handler()`, and is called from DEC board setup. Risks/study: masking uses `d->irq - ioasic_irq_base`, so base must be set consistently; DMA lines are split between `handle_edge_irq` and `handle_fasteoi_irq` based on informational vs error semantics.
