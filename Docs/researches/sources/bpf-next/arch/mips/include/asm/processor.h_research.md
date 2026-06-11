# Research: sources/bpf-next/arch/mips/include/asm/processor.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/processor.h`
- Purpose: core MIPS task/thread architecture definitions: user VA limits, FPU/DSP/watch/COP2 save areas, `thread_struct`, task init constants, register access helpers, and arch prefetch exposure.
- Key symbols: `TASK_SIZE*`, `STACK_TOP`, `union fpureg`, `BUILD_FPR_ACCESS()`, `struct mips_fpu_struct`, `struct thread_struct`, `INIT_THREAD`, `task_pt_regs()`, `return_address()`, and `GET_FP_MODE`/`SET_FP_MODE`.
- Dependencies/integration/risk: depends on CPU features, ABI width, MSA/FPU/DSP/OCTEON options, and scheduler/thread flags. Risk is ABI/state layout sensitivity: `thread_struct` contents are part of low-level context switch and signal/ptrace expectations, and comments warn related offsets must stay in sync elsewhere.
