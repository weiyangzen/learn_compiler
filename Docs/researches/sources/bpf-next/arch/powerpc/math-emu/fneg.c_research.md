# Research: sources/bpf-next/arch/powerpc/math-emu/fneg.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fneg.c`
FP negate implemented as sign-bit toggle on the high word. Extremely small helper used by the main decoder. No risk beyond word-order assumptions.
