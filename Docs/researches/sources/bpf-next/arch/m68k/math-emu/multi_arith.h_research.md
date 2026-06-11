# Research: sources/bpf-next/arch/m68k/math-emu/multi_arith.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/math-emu/multi_arith.h`
Purpose: helper layer for m68k soft-float extended-precision emulation, specifically 64/96/128-bit unsigned mantissa normalize/add/sub/mul/div paths used by `fp_ext`. Key symbols are `fp_denormalize`, `fp_overnormalize`, `fp_addmant`, `fp_addcarry`, `fp_submant`, `fp_multiplymant`, `fp_dividemant`, `fp_putmant128`, plus inline asm macros wrapping `mulu.l`, `divu.l`, `addx/subx`, bitfield ops, and `fp_set_sr()` overflow/inexact signaling from `fp_emu.h`. Integration risk is high because correctness depends on m68k-specific carry semantics, exact shift ranges, and sticky-bit handling; study the `cnt` case splits, 680x0 bitfield instructions, and how `lowmant` carries rounding state into later FP exception/rounding logic.
