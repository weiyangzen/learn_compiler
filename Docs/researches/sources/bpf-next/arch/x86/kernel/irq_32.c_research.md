# Research: sources/bpf-next/arch/x86/kernel/irq_32.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/irq_32.c`
- Purpose: 32-bit IRQ-stack management and low-level hardirq/softirq stack switching.
- Important symbols: per-CPU `softirq_stack_ptr`, `irq_init_percpu_irqstack()`, `do_softirq_own_stack()`, `__handle_irq()`, plus optional stack-overflow diagnostics under `CONFIG_DEBUG_STACKOVERFLOW`.
- Stack switching: `execute_on_irq_stack()` avoids nested switching if already on the hardirq stack, stores previous ESP at stack bottom, optionally logs overflow, and invokes `desc->handle_irq` on the hardirq stack.
- Allocation: hardirq and softirq stacks are allocated per CPU from page allocator pages sized by `THREAD_SIZE_ORDER`.
- Integration role: `irq.c` calls `__handle_irq()` on 32-bit only; softirq own-stack support plugs into generic softirq execution.
- Study note: the file assumes thread stacks are power-of-two aligned and uses raw ESP exchanges rather than higher-level helpers.
