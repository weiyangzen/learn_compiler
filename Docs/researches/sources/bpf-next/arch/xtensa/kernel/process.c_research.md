# Research: sources/bpf-next/arch/xtensa/kernel/process.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/process.c`
Purpose: process/thread lifecycle and coprocessor ownership management. Key symbols: coprocessor flush/release helpers, `arch_cpu_idle`, `exit_thread`, `flush_thread`, `arch_dup_task_struct`, `copy_thread`, `__get_wchan`, exported `pm_power_off`, SSP guard storage. Dependencies: SMP call-function, ptrace HW breakpoints, ABI-specific stack-frame construction. Integration role: fork/clone/exec/exit/sleep and lazy coprocessor state converge here. Risks/study notes: `copy_thread` has subtle `CLONE_VM` windowed-ABI handling to avoid shared live-window corruption.
