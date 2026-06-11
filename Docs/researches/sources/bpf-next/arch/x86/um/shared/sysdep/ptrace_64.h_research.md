# Research: sources/bpf-next/arch/x86/um/shared/sysdep/ptrace_64.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/ptrace_64.h`
Purpose: extends shared ptrace macros for x86_64-specific registers and syscall argument mapping. Important symbols: `HOST_FS_BASE`, `HOST_GS_BASE`, segment aliases if libc lacks them, `UPT_R8..R15`, syscall arg macros. Integration role: glue between generated host offsets and generic UML code. Risks/study notes: local fallback definitions compensate for missing libc ptrace ABI constants.
