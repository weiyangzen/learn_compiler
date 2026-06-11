# Research: sources/bpf-next/arch/um/kernel/skas/syscall.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/syscall.c`
Purpose: top-level UML syscall dispatch after trapping from userspace. Important symbols: `handle_syscall()`, initialization of syscall number/return value, `secure_computing()`, `sys_call_table[]`, time-travel adjustments around `__NR_sched_yield`. Dependencies: ptrace/seccomp trap path feeds `uml_pt_regs`, syscall tracing hooks in `ptrace.c`, time-travel globals, and the architecture syscall table. Integration role: emulates the guest syscall boundary and ensures tracing, seccomp, and time-travel bookkeeping happen in the right order. Risks/study notes: direct call through `sys_call_table[syscall]` assumes correct register marshalling; time-travel mode adds artificial jiffies/delays on specific syscalls and error paths to avoid guest hangs.
