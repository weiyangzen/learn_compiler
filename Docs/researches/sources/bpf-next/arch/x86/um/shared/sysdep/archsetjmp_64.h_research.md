# Research: sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp_64.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/shared/sysdep/archsetjmp_64.h`
Purpose: defines 64-bit `jmp_buf` field layout and IP/SP field names. Integration role: pairs with `setjmp_64.S` and host register extraction. Risks/study notes: same ABI sensitivity as 32-bit version.
