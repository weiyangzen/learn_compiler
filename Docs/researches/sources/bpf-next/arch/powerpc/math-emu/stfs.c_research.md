# Research: sources/bpf-next/arch/powerpc/math-emu/stfs.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/stfs.c`
Converts an emulated double register image to single precision, packs it, and stores to user memory unless an enabled trap should prevent the store. Important symbols are `FP_CONV`, `_FP_PACK_CANONICAL`, `_FP_PACK_RAW_1_P`, and `__FPU_TRAP_P()`. Risk is subtle: store suppression depends on exception/trap state, so side effects must match hardware ordering.
