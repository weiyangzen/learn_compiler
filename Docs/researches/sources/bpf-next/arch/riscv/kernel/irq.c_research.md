# Research: sources/bpf-next/arch/riscv/kernel/irq.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/irq.c`
- Purpose: IRQ controller node accessors, optional per-CPU IRQ/shadow-call stacks, and IRQ subsystem initialization.
- Important symbols: `riscv_set_intc_hwnode_fn()`, `riscv_get_hart_index()`, `irq_shadow_call_stack_ptr`, `irq_stack_ptr`, `init_IRQ()`, `do_softirq_own_stack()`.
- Dependencies: OF/fwnode APIs, SCS, IRQ stack allocators, IRQ chip init, SBI IPI init.
- Integration role: sets up per-CPU interrupt execution context and starts the interrupt-controller stack.
- Risks: hart-index interpretation depends on optional DT property `riscv,hart-indexes`; absent property falls back to logical index, which may be wrong if firmware intended different routing IDs.
- Study notes: with `CONFIG_VMAP_STACK`, IRQ stacks are separately vmalloc’d; otherwise they are static per-CPU arrays.
