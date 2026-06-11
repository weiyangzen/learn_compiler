# Research: sources/bpf-next/arch/m68k/kernel/ints.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/ints.c`
- Core IRQ setup glue: initializes auto-vector IRQ chips, optional user-vector IRQ range, controller overrides, startup/shutdown vector patching, Q40 IRQ canonicalization, and bad-interrupt accounting.
- Important symbols: `auto_irq_chip`, `user_irq_chip`, `m68k_setup_auto_interrupt()`, `m68k_setup_user_interrupt()`, `m68k_setup_irq_controller()`, `m68k_irq_startup_irq()`, `handle_badint()`, extern fixup words `auto_irqhandler_fixup`/`user_irqvec_fixup`.
- Integration/risk/study notes: writes directly into `vectors[]`, so correctness depends on trap/vector assembly stubs and vector numbering (`IRQ_AUTO_*`, `IRQ_USER`, `VEC_SPUR`). Note the user-vector setup loop starts at IRQ 0-relative indices; verify that against the arch IRQ numbering contract if auditing behavior.
