# Research: sources/gcc/gcc/testsuite/jit.dg/test-pr95306-builtin-types.c
## Purpose
Regression test for builtin lookup, ensuring several builtin functions are discoverable through `gcc_jit_context_get_builtin_function`.

## Important APIs/Data Structures
The key API is `gcc_jit_context_get_builtin_function`. The file checks three representative names: `__atomic_load`, `__builtin_memcpy`, and `__builtin_sadd_overflow`.

## Control Flow
`create_code` performs three `CHECK_NON_NULL` lookups on builtin names and emits no generated functions. `verify_code` only checks that compilation produced a non-null result.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This is a reflection and symbol-registration test for libgccjit’s builtin catalog rather than a code-generation test.

## Risks
Builtin availability can regress if registration tables change, if front-end exposure differs by target, or if lookup names drift. Since the builtins are not called, only discovery is validated.

## Test/Build Signals
The file passes when all builtin lookups succeed and compilation returns a valid result.
