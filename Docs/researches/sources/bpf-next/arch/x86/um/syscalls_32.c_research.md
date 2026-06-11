# Research: sources/bpf-next/arch/x86/um/syscalls_32.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/syscalls_32.c`
Purpose: 32-bit UML-specific syscall implementation stubbing `arch_prctl` as invalid. Integration role: fills a syscall slot expected by shared tables while documenting absence on i386 UML. Risks/study notes: intentionally returns `-EINVAL`, not `-ENOSYS`.
