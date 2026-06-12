# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/longcall-2.c

## Purpose
This file checks long-call handling. One variant verifies the `__longcall__` attribute during PIC compilation, while the runnable variant ensures `-mlongcall` does not break ordinary code generation or nested-function references.

## Important APIs/Data Structures
`abort`, `bar`, `main`, `foo`

## Control Flow
Key entry points are `bar`, `main`, `foo`. Macro expansion drives much of the coverage through `VAL 12345678`. It also contains 2 conditional branch site(s), which are usually the code patterns the backend is expected to optimize or fuse.

## Dependencies
Build options: `/* { dg-options "-mlongcall" } */`.

## Integration Points
Runnable cases integrate with the execution harness as well, using `abort()` to turn any semantic mismatch into a hard test failure.

## Risks
Runnable cases mix semantic validation with hardware availability, so missing runtime support can mask backend intent.

## Test/Build Signals
Mode: `/* { dg-do run } */`.
