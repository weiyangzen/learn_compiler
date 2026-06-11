# Research: sources/bpf-next/arch/mips/kernel/irq_txx9.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/irq_txx9.c`
Purpose: IRQ chip/dispatcher for TXx9 interrupt controller.

Key symbols/configuration: local register layout `struct txx9_irc_reg`, per-line config array `txx9irq[]`, mask/unmask/ack/type methods, `txx9_irq_init()`, `txx9_irq_set_pri()`, and `txx9_irq()`.

Dependencies/integration: raw MMIO through mapped `txx9_ircptr`, generic IRQ core, and controller-specific concepts such as interrupt level registers (`ilr`), control mode (`cr`), and status clear (`scr`).

Risks/study notes: level masking is implemented by writing a disabled priority rather than a dedicated mask bit. Edge-triggered acks need explicit status clear in `scr`, so incorrect type programming would break delivery or leave interrupts latched.
