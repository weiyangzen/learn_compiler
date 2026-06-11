# Research: sources/bpf-next/arch/powerpc/math-emu/lfs.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/lfs.c`
Loads a 32-bit float from user memory, unpacks it as single, converts to double format with `FP_CONV`, then stores into the emulated FP register image; NaNs get special raw packing to preserve expected representation. Dependencies are `single.h`, `double.h`, and user-copy helpers. The NaN-special-case is the main study point.
