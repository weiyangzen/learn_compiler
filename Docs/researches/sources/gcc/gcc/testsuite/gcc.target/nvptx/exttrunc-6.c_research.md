# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/exttrunc-6.c

## Purpose
This NVPTX testsuite file targets instruction selection and conversion lowering. The active entry points are `exttrunc_di2_si`.

## Important APIs/Data Structures
Defined functions: `exttrunc_di2_si`. Representative backend artifacts include `mov.u64 %r[0-9]*, %ar0`, `mov.`, `cvt.s64.s32`, `cvt.`.

## Control Flow
`exttrunc_di2_si` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for instruction selection and conversion lowering. Success is judged through assembler-visible patterns such as `mov.u64 %r[0-9]*, %ar0`, `mov.`, `cvt.s64.s32` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O2" }. Final checks: `{ dg-final { scan-assembler-times "mov\.u64\t%r\[0-9\]*, %ar0" 1 } }`, `{ dg-final { scan-assembler-times "mov\." 1 } }`, `{ dg-final { scan-assembler-times "cvt\.s64\.s32" 1 } }`, `{ dg-final { scan-assembler-times "cvt\." 1 } }`.
