# Research: sources/bpf-next/arch/x86/kernel/dumpstack_64.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/dumpstack_64.c`
Implements x86_64 stack discovery across task, IRQ, entry, and IST exception stacks. Important structures are `exception_stack_names`, `struct estack_pages`, the `estack_pages[]` descriptor table, and discovery helpers `in_exception_stack()`, `in_irq_stack()`, `get_stack_info_noinstr()`, `get_stack_info()`. Dependencies are CPU entry area exception-stack layout macros, hardirq stack pointer conventions, and the common walker. Integration role is accurate multi-stack unwinding on 64-bit kernels; risks are early boot before `cea_exception_stacks` is initialized, guard-page hits, and stack-recursion loops. Study note: exception-stack page descriptors are precomputed so multi-page IST stacks can be classified by page index cheaply.
