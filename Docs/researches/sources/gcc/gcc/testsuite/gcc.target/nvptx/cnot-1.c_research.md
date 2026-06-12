# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/cnot-1.c

## Purpose
This NVPTX testsuite file targets instruction selection and conversion lowering. The active entry points are `test1`.

## Important APIs/Data Structures
Defined functions: `test1`. Representative backend artifacts include `cnot.b`.

## Control Flow
`test1` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for instruction selection and conversion lowering. Success is judged through assembler-visible patterns such as `cnot.b` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O2" }. Final checks: `{ dg-final { scan-assembler-times "cnot.b" 18 } }`.
