# Research: sources/bpf-next/arch/xtensa/include/asm/syscall.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/syscall.h`
Purpose: syscall register ABI helpers. Key symbols: syscall number/value getters/setters, argument register map `{6,3,4,5,8,9}`, `sys_call_table`, special syscall declarations. Integration role: ptrace/seccomp/audit/generic syscall helpers need uniform access to Xtensa pt_regs. Risks/study notes: argument ordering is non-obvious and must match entry assembly exactly.
