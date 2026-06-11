# Research: sources/bpf-next/arch/csky/include/asm/string.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/string.h`
Thin wrapper around ABI string routines, exporting arch string interfaces to C code. It mainly depends on `abi/string.h`; integration is via generic kernel string selection and possible arch overrides in `arch/csky/lib/string.c`.
