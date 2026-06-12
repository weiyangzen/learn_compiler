# Research: sources/gcc/gcc/testsuite/jit.dg/test-target-builtins.c
## Purpose
Checks lookup and use of target-specific builtins, including a bootstrap step needed to populate libgccjit’s internal target-builtin state.

## Important APIs/Data Structures
Key APIs are `gcc_jit_context_get_target_builtin_function`, imported builtin call generation, and a custom `main` that manually acquires, compiles, and releases a dummy context before running the standard repeated harness loop.

## Control Flow
`create_code` looks up `__builtin_ia32_xgetbv` and `__builtin_eh_pointer`, then emits a trivial `main` that calls `__builtin_eh_pointer` and stores the result in a local `void *`. The file’s own `main` first compiles a dummy context to prime builtin registration, then runs `test_jit` five times. `verify_code` only checks that compilation produced a non-null result.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; target is limited to `x86_64`.

## Integration Points
This file is partly a harness customization test and partly a target-builtin discovery/use test. It interacts with internal libgccjit initialization state in a way most tests do not.

## Risks
The explicit bootstrap requirement suggests fragile initialization ordering. If target builtins are not populated at the right time, lookup or call construction can fail despite valid backend support.

## Test/Build Signals
Signals are successful builtin lookup, successful compilation after bootstrap, and five repeated harness iterations without errors.
