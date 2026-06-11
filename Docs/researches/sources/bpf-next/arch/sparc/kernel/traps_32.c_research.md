# Research: sources/bpf-next/arch/sparc/kernel/traps_32.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/traps_32.c`
- Purpose: 32-bit SPARC synchronous/asynchronous trap handling in C, including fatal trap diagnostics, illegal/privileged instruction faults, FPU traps, watchpoints, divide-by-zero, and trap init.
- Important symbols: `die_if_kernel()`, `do_hw_interrupt()`, `do_illegal_instruction()`, `do_memaccess_unaligned()`, `do_fpd_trap()`, `do_fpe_trap()`, `handle_*`, `trap_init()`.
- Dependencies: SPARC `pt_regs`/`reg_window32`, signal helpers, optional `do_mathemu()`, FPU save/load helpers, and `current_thread_info()` offsets checked against assembly constants.
- Integration role: converts low-level trap entries into Linux signals or kernel death paths and validates `thread_info` layout assumptions used by assembly code.
- Risks/study: FPU ownership diverges between SMP and non-SMP builds (`last_task_used_math` vs `TIF_USEDFPU`); `trap_init()`’s offset assertions are a hard coupling point between C structures and assembly ABI.
