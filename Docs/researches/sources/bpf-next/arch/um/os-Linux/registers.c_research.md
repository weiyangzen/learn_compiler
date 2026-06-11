# Research: sources/bpf-next/arch/um/os-Linux/registers.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/registers.c`
Purpose: capture and preserve a baseline host register/FPU state from a traced child. Important symbols: `exec_regs`, `exec_fp_regs`, `init_pid_registers()`, `get_safe_registers()`. Dependencies: ptrace `PTRACE_GETREGS`, arch-specific register init/get-fp helpers, `host_fp_size`. Integration role: seeds safe default register images later reused for stub/syscall setup and userspace launch. Risks/study notes: `exec_fp_regs` is heap-allocated once and assumed valid for the process lifetime; host FP layout comes from arch-specific code.
