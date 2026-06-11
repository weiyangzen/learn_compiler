# Research: sources/bpf-next/arch/powerpc/math-emu/mcrfs.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/mcrfs.c`
Moves an FPSCR field into a CR field and clears the source field bits in FPSCR, with special handling for field 0. This is control-register state manipulation, not arithmetic. Main risk is exact bitfield mapping.
