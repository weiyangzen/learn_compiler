# Research: sources/gcc/gcc/testsuite/jit.dg/test-builtin-types.c

## Purpose
This runtime testcase ensures libgccjit can retrieve builtin functions with nontrivial qualified pointer types and use them in generated IR without compilation failure.

## Important APIs/Data Structures
- Immediately checks availability of `__atomic_fetch_add_4` via `gcc_jit_context_get_builtin_function`.
- Builds volatile/const `void *` pointer types from base `void` and `long`/`int` scalar types.
- Generates exported function `atomics` that prepares arguments for an atomic builtin call.

## Control Flow
- `create_code` verifies builtin presence, constructs the required qualified pointer types, makes a local variable, casts its address appropriately, and emits a builtin call.
- `verify_code` only checks that a non-null result exists; the goal is successful compilation/type handling rather than runtime atomic semantics.

## Dependencies
- Depends on builtin-function metadata being available in libgccjit and the GCC backend.
- Uses `harness.h` for result checks.

## Integration Points
- Focuses on the type system around builtin declarations, especially qualifiers and pointer conversions.
- Important for atomic and low-level intrinsic consumers.

## Risks
- Builtin signature metadata is easy to get wrong, especially with qualifiers and volatile pointers.
- Because verification is compile-success only, some semantic runtime mistakes could escape this test.

## Test/Build Signals
- Main signal is that JIT compilation succeeds and returns a valid result object.
- The upfront non-null builtin lookup is an explicit API-availability check.
