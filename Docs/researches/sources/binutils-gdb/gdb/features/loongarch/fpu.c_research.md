# Research: sources/binutils-gdb/gdb/features/loongarch/fpu.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/fpu.c`
Generated feature builder for LoongArch floating-point state. It creates union type `fputype` overlaying `ieee_single` and `ieee_double`, then emits `f0`-`f31`, eight `fcc*` condition-code registers, and `fcsr`. Dependencies are the tdesc type system plus predefined scalar FP types; risk is representational ambiguity because each 64-bit FP register can be viewed as single or double, so downstream pretty-printing and ABI rules must match that union model.
