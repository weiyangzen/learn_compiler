# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/alloca-4-O3.c

## Purpose
Verify the fake one isn't used if the real PTX 'alloca' is available. The active entry points are `f`.

## Important APIs/Data Structures
Defined functions: `f`. Builtin or runtime touchpoints: `__builtin_stack_save`, `__builtin_alloca`, `__builtin_stack_restore`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`f` snapshots stack state, places an explicit memory barrier, and restores the saved stack position.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-O3 -mno-soft-stack} }`, `{ dg-add-options nvptx_alloca_ptx }`, `{ dg-additional-options -mfake-ptx-alloca }`, `{ dg-additional-options -save-temps }`.

## Integration Points
The file plugs directly into the NVPTX backend path for stack save/restore lowering. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do assemble }. Options: { dg-options {-O3 -mno-soft-stack} }; { dg-add-options nvptx_alloca_ptx }; { dg-additional-options -mfake-ptx-alloca }; { dg-additional-options -save-temps }. Final checks: `{ dg-final { check-function-bodies {** } {} } }`.
