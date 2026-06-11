# Research: sources/bpf-next/arch/m68k/math-emu/fp_arith.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/math-emu/fp_arith.c`
C implementations of core emulated FP arithmetic on `struct fp_ext`: constants `fp_QNaN`/`fp_Inf`, sign ops, add/sub/cmp/test, mul/div, single-precision variants, integer-rounding helpers, remainder/modulo, and scaling. Dependencies include `fp_emu.h` macros (`fp_monadic_check`, `fp_dyadic_check`, `fp_set_sr`, `fp_set_nan`, `fp_set_ovrflw`) and lower-level multi-precision helpers from `multi_arith.h`. Integration role is the arithmetic backend reached from the assembly decoder; study should note that many ops mutate their arguments in place and that `fp_roundint()` is a key shared primitive.
