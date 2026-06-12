# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/brevll-2-O2.c

## Purpose
This NVPTX testsuite file targets instruction selection and conversion lowering. The active entry points are `bitreverse64`.

## Important APIs/Data Structures
Defined functions: `bitreverse64`. Builtin or runtime touchpoints: `__builtin_nvptx_brevll`, `__builtin_abort`. Attributes explicitly exercised include `always_inline`.

## Control Flow
`bitreverse64` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2" }`, `{ dg-additional-options -save-temps }`.

## Integration Points
The file plugs directly into the NVPTX backend path for instruction selection and conversion lowering.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do run }. Options: { dg-options "-O2" }; { dg-additional-options -save-temps }. Final checks: `{ dg-final { scan-assembler-not {\tbrev\.b64\t} } }`, `{ dg-final { scan-assembler-not {\mabort\M} } }`.
