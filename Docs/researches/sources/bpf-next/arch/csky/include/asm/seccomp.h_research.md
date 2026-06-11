# Research: sources/bpf-next/arch/csky/include/asm/seccomp.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/seccomp.h`
Binds generic seccomp to C-SKY by exporting `SECCOMP_ARCH_NATIVE`, syscall count, and native name. Dependency is `asm-generic/seccomp.h`; integration is syscall filtering/audit architecture tagging. Low risk, but correctness depends on `AUDIT_ARCH_CSKY` and `NR_syscalls` matching the syscall table.
