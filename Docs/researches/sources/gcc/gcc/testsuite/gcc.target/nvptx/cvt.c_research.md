# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/cvt.c

## Purpose
This NVPTX testsuite file targets instruction selection and conversion lowering. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. File-scope state under observation: `signed short s`; `signed char c`. Representative backend artifacts include `(?n)cvt.s16.s8.*%r`.

## Control Flow
`foo` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2 -save-temps" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for instruction selection and conversion lowering. Success is judged through assembler-visible patterns such as `(?n)cvt.s16.s8.*%r` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do assemble }. Options: { dg-options "-O2 -save-temps" }. Final checks: `{ dg-final { scan-assembler "(?n)cvt\\.s16\\.s8.*%r" } }`.
