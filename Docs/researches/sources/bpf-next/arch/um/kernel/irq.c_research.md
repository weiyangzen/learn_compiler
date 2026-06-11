# Research: sources/bpf-next/arch/um/kernel/irq.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/irq.c`
- Purpose: core UML IRQ implementation. It multiplexes host FD readiness through epoll/SIGIO into Linux IRQs, supports dynamic IRQ allocation, suspend/resume behavior, and optional time-travel-aware event handling.
- Important symbols: `struct irq_reg`, `struct irq_entry`, `_sigio_handler()`, `activate_fd()`, `um_request_irq()`, `um_free_irq()`, `deactivate_fd()`, `um_irqs_suspend()/resume()`, and `normal_irq_type`.
- Dependencies/integration: depends on `os_*epoll`, SIGIO helpers, Linux IRQ core, and time-travel infrastructure from `linux/time-internal.h`.
- Risks/study notes: read/write readiness for the same FD are tracked separately; epoll callbacks intentionally run mostly lockless after registration; suspend logic selectively disables async notification except for wake/timetravel/SIGIO-workaround cases, so power-management paths are subtle.
