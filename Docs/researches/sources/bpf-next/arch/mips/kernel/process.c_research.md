# Research: sources/bpf-next/arch/mips/kernel/process.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/process.c`
Purpose: Core MIPS task/thread/process support: thread start/copy/exit, stack unwinding, wchan lookup, stack-top calculation, remote backtraces, and per-process FP mode control.

Important symbols/configuration: `start_thread`, `arch_dup_task_struct`, `copy_thread`, `get_frame_info`, `unwind_stack_by_address`, `__get_wchan`, `mips_stack_top`, `mips_set_process_fp_mode`, `mips_dump_regs32/64`. `frame_info_init` analyzes `schedule()` prologue at boot.

Dependencies/integration: Uses pt_regs/thread_struct layout, FPU/MSA/DSP save helpers, kallsyms, IRQ stacks, scheduler symbols, `work_on_cpu`, and thread flags such as `TIF_32BIT_FPREGS`, `TIF_HYBRID_FPREGS`, `TIF_MSA_CTX_LIVE`.

Risks: Prologue-analysis unwinder is heuristic and ISA/microMIPS sensitive; wrong frame parsing breaks backtraces and `wchan`. FP mode switching spans all threads in a process and relies on forced context switches for correctness.

Study notes: The unwinder logic (`is_sp_move_ins`, `is_ra_save_ins`, `get_frame_info`) is the densest part; it reverse-engineers prologues rather than using unwind metadata.
