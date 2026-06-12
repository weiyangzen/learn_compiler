# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alloca-2-O0_-mfake-ptx-alloca.c

## Purpose
This NVPTX testsuite file targets dynamic stack allocation lowering. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Builtin or runtime touchpoints: `__builtin_alloca`.

## Control Flow
`main` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-O0 -mno-soft-stack} }`, `{ dg-additional-options -march=sm_30 }`, `{ dg-additional-options -mfake-ptx-alloca }`, `{ dg-additional-options -save-temps }`.

## Integration Points
The file plugs directly into the NVPTX backend path for dynamic stack allocation lowering.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do run }. Options: { dg-options {-O0 -mno-soft-stack} }; { dg-additional-options -march=sm_30 }; { dg-additional-options -mfake-ptx-alloca }; { dg-additional-options -save-temps }. Final checks: `{ dg-final { scan-assembler-times {(?n)\tcall\t\(%r[0-9]+\), __GCC_nvptx__PTX_alloca_not_supported, \(%r[0-9]+\);$} 2 } }`, `{ dg-final { scan-assembler-times {(?n)^\.extern \.func \(\.param\.u64 %value_out\) __GCC_nvptx__PTX_alloca_not_supported \(\.param\.u64 %in_ar0\);$} 1 } }`.
