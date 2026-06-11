# Research: sources/bpf-next/arch/m68k/kernel/irq.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/irq.c`
- Runtime IRQ dispatch wrapper: `do_IRQ()` installs `irq_regs`, brackets `generic_handle_irq()` with `irq_enter/exit()`, and restores previous regs; also exposes spurious interrupt stats through `/proc/interrupts`.
- Important symbols: `do_IRQ`, global `atomic_t irq_err_count`, `arch_show_interrupts()`.
- Integration/risk/study notes: depends on assembly stubs passing the logical IRQ number correctly and on `ints.c`/machine code mapping vectors to Linux IRQs. Simple file, but it sits on the hot path.
