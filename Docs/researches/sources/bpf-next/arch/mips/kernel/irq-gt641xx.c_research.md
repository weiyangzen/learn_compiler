# Research: sources/bpf-next/arch/mips/kernel/irq-gt641xx.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/irq-gt641xx.c`
Purpose: IRQ chip and dispatcher for GT641xx interrupt controller.

Key symbols/configuration: raw-spinlocked ack/mask/unmask helpers, `gt641xx_irq_chip`, `gt641xx_irq_dispatch()`, and `gt641xx_irq_init()`. `GT641XX_IRQ_TO_BIT()` maps Linux IRQ numbers to controller bits.

Dependencies/integration: uses GT MMIO macros (`GT_READ/WRITE`), generic IRQ core (`irq_set_chip_and_handler`, `handle_level_irq`, `do_IRQ`), and global `irq_err_count`.

Risks/study notes: dispatcher ignores summary bits 0/30/31 and scans only lines 1..29. Cause and mask registers are manipulated under a raw spinlock to protect read-modify-write sequences.
