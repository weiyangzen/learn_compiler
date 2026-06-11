# Research: sources/bpf-next/arch/x86/um/vdso/um_vdso.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/vdso/um_vdso.c`
Purpose: implements UML vDSO entrypoints by turning them into raw syscalls so UML can intercept them. Important symbols: `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_time`, and weak aliases `clock_gettime`, `gettimeofday`, `time`. Dependencies: syscall numbers, x86_64 syscall ABI, userspace-safe headers. Integration role: tiny userspace helper mapped into guest processes. Risks/study notes: unlike native fast vDSOs, this is just a trap veneer; ABI exposure is via symbol names in linker script.
