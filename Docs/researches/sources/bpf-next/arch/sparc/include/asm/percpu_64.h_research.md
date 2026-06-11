# Research: sources/bpf-next/arch/sparc/include/asm/percpu_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/percpu_64.h`
Purpose: sparc64 percpu model using register `g5` as `__local_per_cpu_offset` and, under `CONFIG_SMP`, sourcing remote CPU offsets from `trap_block[__cpu].__per_cpu_base`. It depends on `trap_block.h`, compiler register variables, and generic percpu helpers; integration is deep with low-level trap/CPU bootstrap state. Risk: the design assumes `g5` is reserved correctly and `trap_block` is initialized early; corruption there breaks all percpu accesses.
