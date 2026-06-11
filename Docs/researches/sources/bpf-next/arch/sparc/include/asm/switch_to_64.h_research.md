# Research: sources/bpf-next/arch/sparc/include/asm/switch_to_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/switch_to_64.h`
Purpose: sparc64 context-switch implementation. `prepare_arch_switch()` flushes all windows, while `switch_to()` saves FPU, switches ASI, updates `trap_block` current-thread pointer, saves/restores kernel stack, `wstate`, `cwp`, task pointer, and handles `ret_from_fork` for new children. Integration is with scheduler, trap setup, percpu base handling, and FPU state; risk is very high due to tight coupling to `thread_info`, `trap_block`, and privileged register sequencing.
