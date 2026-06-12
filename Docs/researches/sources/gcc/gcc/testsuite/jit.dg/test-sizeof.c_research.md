# Research: sources/gcc/gcc/testsuite/jit.dg/test-sizeof.c
## Purpose
Validates `gcc_jit_context_new_sizeof` by generating a function that returns the size of a reflected 32-bit integer type.

## Important APIs/Data Structures
Uses `gcc_jit_context_get_int_type(ctxt, 4, 1)` to obtain a 4-byte signed integer type and `gcc_jit_context_new_sizeof` to form the returned rvalue.

## Control Flow
`create_code` emits `my_sizeof()` returning `sizeof(int32_t)` via JIT reflection. `verify_code` resolves the generated function, calls it, and expects `4`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and `stdint.h`.

## Integration Points
This is a small but important bridge between type metadata and generated constant expressions.

## Risks
If sized-int reflection or `sizeof` constant generation is wrong, many downstream layout-sensitive tests would be unreliable. This file isolates that path cleanly.

## Test/Build Signals
The runtime signal is exact equality of the generated `my_sizeof()` result to `4`.
