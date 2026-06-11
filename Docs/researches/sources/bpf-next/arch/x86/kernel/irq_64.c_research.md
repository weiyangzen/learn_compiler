# Research: sources/bpf-next/arch/x86/kernel/irq_64.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/irq_64.c`
- Purpose: 64-bit per-CPU hardirq stack setup.
- Important state: per-CPU `hardirq_stack_inuse` and page-aligned `irq_stack_backing_store`; `irq_init_percpu_irqstack()` maps or points `hardirq_stack_ptr` at the top of each per-CPU IRQ stack.
- VMAP option: with `CONFIG_VMAP_STACK`, `map_irq_stack()` vmaps the backing pages with guard-page semantics; otherwise it uses the backing store directly.
- Integration role: unlike 32-bit, low-level 64-bit entry code handles stack switching elsewhere; this file is only the allocation/mapping half.
- Study note: storing the top-of-stack pointer pre-adjusted avoids hotpath arithmetic later.
