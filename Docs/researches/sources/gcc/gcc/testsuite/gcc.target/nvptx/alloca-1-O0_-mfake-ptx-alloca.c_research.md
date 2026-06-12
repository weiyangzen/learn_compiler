# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alloca-1-O0_-mfake-ptx-alloca.c

## Purpose
This NVPTX testsuite file targets dynamic stack allocation lowering. The active entry points are `f`.

## Important APIs/Data Structures
Defined functions: `f`. Builtin or runtime touchpoints: `__builtin_alloca`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`f` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-O0 -mno-soft-stack} }`, `{ dg-additional-options -march=sm_30 }`, `{ dg-additional-options -mfake-ptx-alloca }`, `{ dg-additional-options -save-temps }`.

## Integration Points
The file plugs directly into the NVPTX backend path for dynamic stack allocation lowering. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do assemble }. Options: { dg-options {-O0 -mno-soft-stack} }; { dg-additional-options -march=sm_30 }; { dg-additional-options -mfake-ptx-alloca }; { dg-additional-options -save-temps }. Final checks: `{ dg-final { check-function-bodies {** } {} } }`, `{ dg-final { scan-assembler-times {(?n)^\.extern \.func \(\.param\.u64 %value_out\) __GCC_nvptx__PTX_alloca_not_supported \(\.param\.u64 %in_ar0\);$} 1 } }`.
