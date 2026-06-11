# Research: sources/bpf-next/arch/xtensa/kernel/ptrace.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/ptrace.c`
Purpose: ptrace/regset implementation and syscall trace hooks. Key symbols: GPR/TIE regset get/set, old `PTRACE_PEEKUSR/POKEUSR`, HW-breakpoint ptrace support, `arch_ptrace`, `do_syscall_trace_enter/leave`. Dependencies: `user_pt_regs`/`elf_xtregs_t`, coprocessor flush helpers, perf breakpoints, seccomp/audit/tracepoints. Integration role: debugger-facing register ABI and syscall stop logic live here. Risks/study notes: window register rotation when exporting/importing regs is nontrivial; syscall tracing can rewrite `regs->syscall` to `NO_SYSCALL`.
