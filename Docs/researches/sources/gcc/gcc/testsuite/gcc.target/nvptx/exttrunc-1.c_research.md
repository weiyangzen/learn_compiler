# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/exttrunc-1.c

## Purpose
This NVPTX testsuite file targets instruction selection and conversion lowering. The active entry points are `exttrunc_hi2_qi`.

## Important APIs/Data Structures
Defined functions: `exttrunc_hi2_qi`. Representative backend artifacts include `mov.u32 %r[0-9]*, %ar0`, `mov.`, `cvt.u32.u32`, `cvt.s32.s8`.

## Control Flow
`exttrunc_hi2_qi` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for instruction selection and conversion lowering. Success is judged through assembler-visible patterns such as `mov.u32 %r[0-9]*, %ar0`, `mov.`, `cvt.u32.u32` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O2" }. Final checks: `{ dg-final { scan-assembler-times "mov\.u32\t%r\[0-9\]*, %ar0" 1 } }`, `{ dg-final { scan-assembler-times "mov\." 1 } }`, `{ dg-final { scan-assembler-times "cvt\.u32\.u32" 1 } }`, `{ dg-final { scan-assembler-times "cvt\.s32\.s8" 1 } }`, `{ dg-final { scan-assembler-times "cvt\." 2 } }`.
