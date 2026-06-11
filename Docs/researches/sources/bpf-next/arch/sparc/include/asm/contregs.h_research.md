# Research: sources/bpf-next/arch/sparc/include/asm/contregs.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/contregs.h`
Purpose: constants for control-register ASI addresses on older SPARC MMUs. Important symbols: `AC_M_*` register offsets for PCR, context pointer, fault status/address, root pointers, TLB replacement control, etc. Dependencies: MMU control code and assembly. Integration role: raw address map for alternate-space control accesses. Risks/study notes: comments encode CPU-family applicability (`s`, `h`, `v`, `t`, `r`), so consumers must know processor family.
