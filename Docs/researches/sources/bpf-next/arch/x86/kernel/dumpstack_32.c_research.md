# Research: sources/bpf-next/arch/x86/kernel/dumpstack_32.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/dumpstack_32.c`
Implements x86_32 stack-type discovery for task, entry, hardirq, softirq, and double-fault stacks. Key functions are `stack_type_name()`, `in_hardirq_stack()`, `in_softirq_stack()`, `in_doublefault_stack()`, and `get_stack_info()`. Dependencies are per-CPU stack pointers from irq code, CPU entry area, TSS state, and the common dumpstack walker. Integration role is supplying architecture-specific stack boundaries/next-stack links for 32-bit backtraces; risks are recursion through malformed `next_sp` values and the need to distinguish software stacks where `end` can be a valid empty-stack pointer. Study note: recursion detection is bitmask-based on `stack_type`.
