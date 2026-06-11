# Research: sources/bpf-next/arch/powerpc/math-emu/fsel.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fsel.c`
Implements `fsel` by unpacking only operand A and choosing between raw register images `frB` and `frC`: NaN or negative nonzero A selects B, otherwise C. No arithmetic on B/C, so payloads are preserved bitwise. Risk is entirely in matching PowerPC’s exact NaN/negative-zero selection semantics.
