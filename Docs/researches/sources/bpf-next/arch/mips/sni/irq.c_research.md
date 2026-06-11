# Research: sources/bpf-next/arch/mips/sni/irq.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/irq.c`
- Purpose/integration: top-level SNI IRQ dispatch glue plus generic ISA PIC cascade handling.
- Key symbols/deps: global function pointer `sni_hwint`, `plat_irq_dispatch()` delegating all platform dispatch, `sni_isa_irq_handler()` via `i8259_irq()`, and `arch_init_irq()` selecting board-specific init by `sni_brd_type`.
- Study notes: the real interrupt hierarchy is split into board files; this file is the platform switchboard.
