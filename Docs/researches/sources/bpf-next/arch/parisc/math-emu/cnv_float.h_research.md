# Research: sources/bpf-next/arch/parisc/math-emu/cnv_float.h

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/cnv_float.h`
- Purpose: conversion macro layer shared by floating/fixed conversion routines. It encodes mantissa extraction, exponent rebiasing, inexact tests, rounding rules, and helper transforms for signed/unsigned 32/64-bit fixed-point values.
- Important symbols/deps: constants `SGL_FX_MAX_EXP`, `DBL_FX_MAX_EXP`, `QUAD_FX_MAX_EXP`; macros like `Sgl_to_dbl_*`, `Dbl_to_sgl_*`, `Int_from_*`, `Dint_from_*`, `Duint_from_*`, `Find_ms_one_bit`, and many rounding/inexact predicates. Risk/study notes: macro-heavy code depends on `float.h`, `sgl_float.h`, and `dbl_float.h` bitfield helpers; operator-precedence and multiple-evaluation hazards are real study points.
