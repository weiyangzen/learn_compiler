# Research: sources/bpf-next/arch/mips/kernel/irq.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/irq.c`
Purpose: generic MIPS IRQ core glue, including IRQ stack allocation, bad/spurious IRQ accounting, and top-level `do_IRQ()` wrappers.

Key symbols/configuration: global `irq_stack[NR_CPUS]`, `ack_bad_irq()`, `irq_err_count`, `init_IRQ()`, `do_IRQ()`, and optionally `do_domain_IRQ()` under `CONFIG_IRQ_DOMAIN`. `CONFIG_DEBUG_STACKOVERFLOW` adds stack margin checks.

Dependencies/integration: calls arch hook `arch_init_irq()`, uses generic IRQ enter/exit and `generic_handle_irq`, allocates per-CPU IRQ stacks with `__get_free_pages`, and is referenced by exception entry assembly.

Risks/study notes: no visible failure handling for IRQ stack allocation. `init_IRQ()` clears `ST0_IM` when `cpu_has_veic`, showing architecture-specific interrupt mode setup before platform init.
