# Research: sources/gcc/gcc/testsuite/jit.dg/test-long-names.c
## Purpose
Stresses libgccjit identifier handling with approximately 65 KB names for a struct, function, local, and block.

## Important APIs/Data Structures
Uses the `long_names` buffer set and helper routines `populate_name` and `populate_names` to synthesize deterministic oversized identifiers. JIT-side it exercises `gcc_jit_context_new_opaque_struct`, `gcc_jit_context_new_function`, `gcc_jit_function_new_local`, and `gcc_jit_function_new_block`.

## Control Flow
The helpers build the long names before code generation. `create_code` then emits a tiny function that assigns `42` to a long-named local and returns it. `verify_code` looks up the generated function by the same long name and executes it.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and host string formatting helpers from `stdio.h` and `stdlib.h`.

## Integration Points
This is primarily an API boundary test: it checks identifier storage, hashing, lookup, and debug-name transport across build and symbol-resolution stages.

## Risks
Oversized identifiers can expose truncation, allocation, or symbol-table bugs. They can also break output formatting or host lookup if names are not preserved exactly.

## Test/Build Signals
The runtime signal is simple but strong: the function must be retrievable by its full long name and return `42`.
