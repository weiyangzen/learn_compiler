# Research: sources/bpf-next/arch/m68k/apollo/dn_ints.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/apollo/dn_ints.c`
- Purpose: Apollo IRQ controller implementation for 16 PIC-backed interrupts.
- Important symbols: `apollo_irq_startup()`, `apollo_irq_shutdown()`, `apollo_irq_eoi()`, `apollo_irq_chip`, and `dn_init_IRQ()`.
- Dependencies: PIC base addresses `pica`/`picb`, generic `m68k_setup_user_interrupt()` and `m68k_setup_irq_controller()`.
- Integration role: maps user vector block `VEC_USER + 96` to 16 Apollo IRQs handled as `handle_fasteoi_irq`.
- Risks/study notes: startup/shutdown directly clear/set PIC mask bits based on IRQ number split at 8. EOI writes both PICs unconditionally, which is simple but coarse.
