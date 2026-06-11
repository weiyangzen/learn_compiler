# Research: sources/bpf-next/arch/powerpc/math-emu/stfiwx.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/stfiwx.c`
Stores only the low 32-bit integer word (`frS[1]`) of an FP register image to user memory. Purpose is emulating `stfiwx`. Very small helper with straightforward fault semantics.
