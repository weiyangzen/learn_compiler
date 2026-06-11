# Research: sources/bpf-next/arch/mips/loongson2ef/common/bonito-irq.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/bonito-irq.c`
Purpose: Bonito/Loongson interrupt chip setup for 32 board-level IRQs.

Important symbols/configuration: simple `bonito_irq_enable/disable`, `bonito_irq_type`, and `bonito_irq_init()` assigning `handle_level_irq`; Loongson2E additionally reserves IRQ 10 for `"dma_timeout"` via `request_irq(no_action)`.

Dependencies/integration: depends on Loongson MMIO globals/macros like `LOONGSON_INTENSET/CLR`.

Risks: very thin chip driver; DMA-timeout IRQ reservation is platform-specific and easy to miss.

Study notes: this is a straightforward mask/unmask controller, not a full domain-based irqchip.
