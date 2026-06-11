# Research: sources/bpf-next/arch/um/include/shared/irq_user.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/irq_user.h`
- Purpose: user-side SIGIO/SIGCHLD IRQ glue declarations.
- Important symbols: `enum um_irq_type`, `sigio_handler()`, `sigchld_handler()`, `free_irq_by_fd()`, `deactivate_fd()`, `deactivate_all_fds()`.
- Dependencies/integration: host-signal layer and `kernel/irq.c`.
- Risks/study notes: FDs can carry separate read/write IRQ registrations, which shapes the internal IRQ bookkeeping.
