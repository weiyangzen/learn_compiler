# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/float16-1.c

## Purpose
This NVPTX testsuite file targets option-to-macro mapping and PTX target selection. The active entry points are `load`.

## Important APIs/Data Structures
Defined functions: `load`. File-scope state under observation: `_Float16 var`. Representative backend artifacts include `ld.b16`, `cvt.f32.f16`, `cvt.rn.f16.f32`, `st.b16`.

## Control Flow
`load` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2 -ffast-math -misa=sm_53 -mptx=_" }`, `{ dg-additional-options "-mexperimental" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for option-to-macro mapping and PTX target selection. Success is judged through assembler-visible patterns such as `ld.b16`, `cvt.f32.f16`, `cvt.rn.f16.f32` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O2 -ffast-math -misa=sm_53 -mptx=_" }; { dg-additional-options "-mexperimental" }. Final checks: `{ dg-final { scan-assembler-times "ld.b16" 2 } }`, `{ dg-final { scan-assembler-times "cvt.f32.f16" 1 } }`, `{ dg-final { scan-assembler-times "cvt.rn.f16.f32" 1 } }`, `{ dg-final { scan-assembler-times "st.b16" 2 } }`, `{ dg-final { scan-assembler-times "add.f16" 1 } }`, `{ dg-final { scan-assembler-times "sub.f16" 1 } }`, `{ dg-final { scan-assembler-times "mul.f16" 1 } }`, `{ dg-final { scan-assembler-times "cvt.rn.f16.f64" 6 } }`.
