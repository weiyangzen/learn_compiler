# Research: sources/bpf-next/arch/x86/um/sysrq_64.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/sysrq_64.c`
Purpose: 64-bit UML register dump for debugging. Important symbol: `show_regs()`. Dependencies: module list, current task, utsname, ptrace accessors. Integration role: diagnostic visibility during faults/sysrq. Risks/study notes: prints symbolic RIP via `%pS`, so kallsyms availability affects usefulness.
