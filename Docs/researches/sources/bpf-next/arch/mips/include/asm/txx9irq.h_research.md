# Research: sources/bpf-next/arch/mips/include/asm/txx9irq.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/txx9irq.h`
- TX39/TX49 interrupt-controller base numbering and public API.
- Key symbols: `TXX9_IRQ_BASE` derived from CPU or i8259 base, `TXx9_MAX_IR`, and prototypes `txx9_irq_init`, `txx9_irq`, `txx9_irq_set_pri`.
- Study note: this is the bridge from generic IRQ numbering into TXx9-specific controller state.
