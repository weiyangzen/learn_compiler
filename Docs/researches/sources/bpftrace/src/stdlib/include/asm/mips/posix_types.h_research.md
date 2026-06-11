# Research: sources/bpftrace/src/stdlib/include/asm/mips/posix_types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/mips/posix_types.h`
Purpose: MIPS overrides `__kernel_daddr_t` and then imports generic POSIX kernel typedefs. Important symbols/configuration: `__kernel_daddr_t` plus dependence on `asm/sgidefs.h`. Dependencies: `asm-generic/posix_types.h`. Integration: small arch hook for MIPS type compatibility. Risks/study notes: despite the tiny diff, such overrides can affect struct field layout and syscall wrappers.
