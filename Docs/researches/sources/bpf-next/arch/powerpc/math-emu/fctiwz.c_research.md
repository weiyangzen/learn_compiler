# Research: sources/bpf-next/arch/powerpc/math-emu/fctiwz.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fctiwz.c`
Same conversion as `fctiw`, but temporarily forces `FP_RND_ZERO` in `__FPU_FPSCR` and restores the prior FPSCR afterward. Important symbol is the save/restore of `fpscr`. Risk: localized FPSCR mutation must stay paired.
