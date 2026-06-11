# Research: sources/bpf-next/arch/um/include/shared/longjmp.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/longjmp.h`
- Purpose: wraps `setjmp`/`longjmp` for UML with signal-mask preservation.
- Important symbols: `UML_LONGJMP`, `UML_SETJMP`.
- Dependencies/integration: depends on signal-state helpers from `os.h`.
- Risks/study notes: `UML_SETJMP` restores traced signal state after nonlocal jumps, which is easy to miss when reasoning about control flow.
