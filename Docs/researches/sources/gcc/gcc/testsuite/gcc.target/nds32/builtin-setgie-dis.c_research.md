# Research: sources/gcc/gcc/testsuite/gcc.target/nds32/builtin-setgie-dis.c

## Purpose
Verify that we generate setgie.d instruction with builtin function. The active entry points are `test`.

## Important APIs/Data Structures
Defined functions: `test`. Builtin or runtime touchpoints: `__builtin_nds32_setgie_dis`. Representative backend artifacts include `setgie.d`.

## Control Flow
`test` calls NDS32 builtins directly so the backend must materialize the corresponding instructions.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O0" }`.

## Integration Points
The file plugs directly into the NDS32 backend path for builtin instruction expansion. Success is judged through assembler-visible patterns such as `setgie.d` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O0" }. Final checks: `{ dg-final { scan-assembler "\\tsetgie.d" } }`.
