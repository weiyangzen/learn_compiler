# Research: sources/bpf-next/arch/powerpc/math-emu/lfd.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/lfd.c`
Loads an 8-byte double image from user memory into an emulated FP register image using `copy_from_user`. This is a pure data-movement helper used by `math.c`. Risk is only fault propagation.
