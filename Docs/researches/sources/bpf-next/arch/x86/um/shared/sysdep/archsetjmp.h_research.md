# Research: sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp.h`
Purpose: selects bitness-specific `jmp_buf` definition and declares `get_thread_reg()`. Integration role: shared header used by host/userspace-facing UML code. Risks/study notes: depends on host compile target (`__i386__`), not guest config symbol.
