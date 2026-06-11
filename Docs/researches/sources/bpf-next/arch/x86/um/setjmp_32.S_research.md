# Research: sources/bpf-next/arch/x86/um/setjmp_32.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/setjmp_32.S`
Purpose: 32-bit kernel-local `setjmp`/`longjmp` preserving callee-saved state and return address. Important symbols: `kernel_setjmp`, `kernel_longjmp`. Dependencies: expected `jmp_buf` layout documented in comments. Integration role: used by early fault/bug probing and potentially other non-local control flows. Risks/study notes: stack/return-address handling is delicate; `_REGPARM` calling convention is supported.
