# Research: sources/gcc/gcc/testsuite/jit.dg/test-reading-struct.c
## Purpose
Tests reading and writing of struct fields by generating one function that multiplies fields from a pointer argument and another that constructs a local struct and calls the first function.

## Important APIs/Data Structures
Defines host `struct bar { int x; int y; }` and builds a matching JIT struct type and `const struct bar *` pointer type. Important APIs are `gcc_jit_rvalue_dereference_field`, `gcc_jit_lvalue_access_field`, `gcc_jit_lvalue_get_address`, and `gcc_jit_context_new_call`.

## Control Flow
`create_code` emits exported `test_reading(const struct bar *f)` that returns `f->x * f->y`, then emits exported `test_writing()` that creates local `tmp`, assigns `x = 5` and `y = 7`, passes `&tmp` into `test_reading`, and returns the result. `verify_code` resolves `test_writing` and expects `35`.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This covers aggregate local storage, const-qualified pointer types, field writes, field reads through a pointer, and generated intra-module calls.

## Risks
Incorrect struct layout or field access lowering would break both functions. Passing the address of a stack local into another generated function also exercises ABI and pointer correctness.

## Test/Build Signals
The runtime signal is a direct semantic check that `test_writing()` returns `35`.
