# Research: sources/bpf-next/arch/powerpc/math-emu/fadd.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fadd.c`
Double-precision add emulator using soft-fp macros: unpack `frA/frB`, `FP_ADD_D`, then `__FP_PACK_D`. Returns `FP_CUR_EXCEPTIONS` for FPSCR handling by the caller. Dependency is fully on `soft-fp`/`double.h`; study note: this is the template most arithmetic ops follow.
