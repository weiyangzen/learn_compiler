# Research: sources/bpf-next/arch/sparc/include/asm/processor_64.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/processor_64.h`
Purpose: sparc64 task-size, stack-top, lightweight `thread_struct`, exec startup, prefetch, and math-emulation declarations. `TASK_SIZE[_OF]` depends on `TIF_32BIT`; `start_thread()` and `start_thread32()` clear window state, reset floating-point context, and manage `utraps`; prefetch helpers use SPARC-specific `prefetch` mnemonics. Integration is with exec, compat mode, scheduler context, and FPU handling; risk is strong dependence on thread_info layout, `wstate`, and 32-bit/64-bit mixed ABI rules.
