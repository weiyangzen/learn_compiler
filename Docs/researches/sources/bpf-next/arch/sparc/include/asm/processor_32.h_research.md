# Research: sources/bpf-next/arch/sparc/include/asm/processor_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/processor_32.h`
Purpose: sparc32 task/thread ABI definitions and thread start helper. `TASK_SIZE`, `STACK_TOP`, `struct thread_struct`, `INIT_THREAD`, and `start_thread()` define how a new userspace frame is built, including register-window initialization in inline asm; it also exposes `KSTK_EIP/ESP`, `do_mathemu`, and `sparc_idle`. Integration is with exec/fork, ptrace, and FPU emulation; risk is that `start_thread()` hardcodes register-window layout and PSR semantics.
