# Research: sources/bpf-next/arch/parisc/kernel/ptrace.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/ptrace.c`
- Purpose/integration: Implements PA-RISC `ptrace`, syscall tracing, regset exposure, compat offset translation, and stack/register query helpers for debugging/profiling subsystems.
- Key symbols/deps/risks/study notes: `arch_ptrace()`, `compat_arch_ptrace()`, `do_syscall_trace_enter()/exit()`, `gpr_get/set()`, `fpr_get/set()`, `task_user_regset_view()`, `regs_query_register_*()` depend on generic ptrace/regset code, thread flags, audit, seccomp, and tracepoints. Two visible risks stand out: `PTRACE_GET/SET*REGS` use `task_user_regset_view(current)` instead of `task_user_regset_view(child)`, which looks wrong for compat tracing, and `trace_sys_exit(regs, regs->gr[20])` passes the syscall number register rather than the visible return-value register `gr[28]`.
