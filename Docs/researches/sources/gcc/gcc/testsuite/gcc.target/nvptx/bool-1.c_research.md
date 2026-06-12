# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/bool-1.c

## Purpose
This NVPTX testsuite file targets instruction selection and conversion lowering. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. Representative backend artifacts include `cvt.u16.u8`, `cvt.u32.u16`, `cvt.u32.u8`, `setp.eq.u32`.

## Control Flow
`foo` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for instruction selection and conversion lowering. Success is judged through assembler-visible patterns such as `cvt.u16.u8`, `cvt.u32.u16`, `cvt.u32.u8` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O2" }. Final checks: `{ dg-final { scan-assembler-not "cvt.u16.u8" } }`, `{ dg-final { scan-assembler-not "cvt.u32.u16" } }`, `{ dg-final { scan-assembler-not "cvt.u32.u8" } }`, `{ dg-final { scan-assembler-times "setp.eq.u32" 2 } }`, `{ dg-final { scan-assembler-times "selp.u32" 1 } }`, `{ dg-final { scan-assembler-times "and.pred" 1 } }`.
