# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/__builtin_stack_save___builtin_stack_restore-1-sm_30.c

## Purpose
Document what we do for '__builtin_stack_save()', '__builtin_stack_restore()'. The active entry points are `f`.

## Important APIs/Data Structures
Defined functions: `f`. File-scope state under observation: `void *p`. Builtin or runtime touchpoints: `__builtin_stack_save`, `__builtin_stack_restore`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`f` snapshots stack state, places an explicit memory barrier, and restores the saved stack position.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-O3 -mno-soft-stack} }`, `{ dg-additional-options -march=sm_30 }`, `{ dg-additional-options -save-temps }`.

## Integration Points
The file plugs directly into the NVPTX backend path for stack save/restore lowering. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do assemble }. Options: { dg-options {-O3 -mno-soft-stack} }; { dg-additional-options -march=sm_30 }; { dg-additional-options -save-temps }. Final checks: `{ dg-final { check-function-bodies {** } {} } }`.
