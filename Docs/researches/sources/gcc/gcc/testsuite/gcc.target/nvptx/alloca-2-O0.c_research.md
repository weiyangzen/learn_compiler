# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alloca-2-O0.c

## Purpose
This NVPTX testsuite file targets dynamic stack allocation lowering. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Builtin or runtime touchpoints: `__builtin_alloca`.

## Control Flow
`main` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-O0 -mno-soft-stack} }`, `{ dg-add-options nvptx_alloca_ptx }`, `{ dg-additional-options -save-temps }`.

## Integration Points
The file plugs directly into the NVPTX backend path for dynamic stack allocation lowering.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do link }; { dg-do run { target nvptx_runtime_alloca_ptx } }. Options: { dg-options {-O0 -mno-soft-stack} }; { dg-add-options nvptx_alloca_ptx }; { dg-additional-options -save-temps }. Final checks: `{ dg-final { scan-assembler-times {(?n)\talloca\.u64\t%r[0-9]+_local, %r[0-9]+;$} 2 } }`.
