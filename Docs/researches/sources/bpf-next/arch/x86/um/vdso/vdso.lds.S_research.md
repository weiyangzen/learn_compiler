# Research: sources/bpf-next/arch/x86/um/vdso/vdso.lds.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/vdso/vdso.lds.S`
Purpose: 64-bit UML vDSO linker script wrapper that sets prelink address and exported symbol versions. Important symbols/config: `VDSO_PRELINK`, versioned exports for `clock_gettime/gettimeofday/time` and `__vdso_*`, `VDSO64_PRELINK`. Integration role: controls userspace ABI of the UML vDSO. Risks/study notes: symbol export list is the ABI boundary; adding/removing names is user-visible.
