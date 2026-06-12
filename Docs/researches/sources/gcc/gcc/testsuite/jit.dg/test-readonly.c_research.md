# Research: sources/gcc/gcc/testsuite/jit.dg/test-readonly.c
## Purpose
Checks that a global marked readonly is emitted into read-only data sections.

## Important APIs/Data Structures
Creates exported global `foo`, initializes it with integer constant `10`, and marks it via `gcc_jit_global_set_readonly`. The file intentionally disables default optimization tweaking from the harness.

## Control Flow
`create_code` performs only global creation, initializer assignment, and readonly tagging. There is no runtime verifier; compile-to-assembler mode is used instead.

## Dependencies
Depends on `libgccjit.h` and `harness.h`, with compile-to-file configuration enabled.

## Integration Points
This test sits at the interface between libgccjit variable metadata and backend section placement.

## Risks
Readonly metadata can be lost during lowering, causing symbols to land in writable sections. Different object formats may express the result differently, so the scan pattern is somewhat backend-specific.

## Test/Build Signals
The test requires assembler output to exist and to contain a `.rodata` section directive.
