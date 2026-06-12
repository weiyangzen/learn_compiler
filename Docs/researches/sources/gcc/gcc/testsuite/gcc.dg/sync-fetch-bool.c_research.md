# Research: sources/gcc/gcc/testsuite/gcc.dg/sync-fetch-bool.c

## Purpose
This file is a GCC testsuite case for `sync-fetch-bool.c` focused on legacy `__sync_*` atomic builtin handling. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It validates the older GCC atomic builtin family, including typing, return-value semantics, and code-generation or diagnostic expectations. The visible callable surface centers on test_sync_atomic_bool, test_sync_bool. Compilation is shaped by options such as -pedantic-errors -std=c11.

## Important APIs/data structures
- Functions declared or defined in the file: test_sync_atomic_bool, test_sync_bool.

## Control flow
Control enters through test_sync_atomic_bool, test_sync_bool when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler pipeline dependencies are selected with options such as -pedantic-errors -std=c11. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -pedantic-errors -std=c11. `dg-error` contributes operand type ._Atomic _Bool \\*. is incompatible with argument 1 of .__sync_fetch_and_add., operand type ._Atomic _Bool \\*. is incompatible with argument 1 of .__sync_fetch_and_sub., operand type ._Atomic _Bool \\*. is incompatible with argument 1 of .__sync_fetch_and_and., operand type ._Atomic _Bool \\*. is incompatible with argument 1 of .__sync_fetch_and_xor., operand type ._Atomic _Bool \\*. is incompatible with argument 1 of .__sync_fetch_and_or., and 19 more. The source path `sources/gcc/gcc/testsuite/gcc.dg/sync-fetch-bool.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 54 source lines, 4295 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 24 `dg-error` marker(s), legacy `__sync_*` atomic builtin handling.
