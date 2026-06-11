# Research: sources/bpf-next/arch/x86/um/setjmp_64.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/setjmp_64.S`
Purpose: 64-bit kernel-local `setjmp`/`longjmp`. Important symbols: `kernel_setjmp`, `kernel_longjmp`. Dependencies: fixed `jmp_buf` layout with saved `rbx/rsp/rbp/r12-r15/rip`. Integration role: same control-flow primitive as 32-bit variant. Risks/study notes: no personality or unwind metadata; intended for internal control recovery only.
