# Research: sources/bpf-next/arch/x86/include/asm/inst.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/inst.h`
Assembler-only macros for generating byte encodings for instructions unsupported by older binutils, including register-number extraction, REX prefix generation, and MODRM emission. Its integration role is build-time encoding portability; the risk is silent misuse with invalid register names or width mismatches.
