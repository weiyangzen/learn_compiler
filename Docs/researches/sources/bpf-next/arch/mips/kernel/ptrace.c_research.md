# Research: sources/bpf-next/arch/mips/kernel/ptrace.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/ptrace.c`
Purpose: Main MIPS ptrace/regset implementation for native tasks, including GPR/FPR/MSA/DSP access, watch registers, syscall trace hooks, and user regset views.

Important symbols/configuration: `ptrace_getregs/setregs`, watch register handlers, regset get/set helpers (`gpr32/64_*`, `fpr_*`, `msa_*`, `dsp32/64_*`), `task_user_regset_view`, `arch_ptrace`, `syscall_trace_enter/leave`, `regs_query_register_offset`. Feature-gated by `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_HAS_MSA`, ABI config.

Dependencies/integration: Hooks generic ptrace/regset core, audit/seccomp/tracepoints, MIPS syscall decoding (`mips_syscall_update_nr`, indirect syscall detection), thread FPU/DSP/MSA state, and `pt_regs` layout.

Risks: Many ABI combinations (o32/n32/n64, 32-bit regs, hybrid FP) share codepaths; partial regset writes rely on size alignment assumptions; direct `PTRACE_PEEKUSR/POKEUSR` offsets are arch ABI surface and must remain stable.

Study notes: Separate “legacy ptrace requests” and modern regset flow mentally. The file is also the syscall tracing bridge between low-level syscall entry assembly and generic tracing/audit.
