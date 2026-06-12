# Research: sources/gcc/gcc/testsuite/jit.dg/test-accessing-union.c

## Purpose
This runtime test validates libgccjit support for union construction and field overlay semantics by writing one union member and reading another.

## Important APIs/Data Structures
- Native union `int_or_float` with `as_int` and `as_float`.
- JIT builders `gcc_jit_context_new_union_type`, `gcc_jit_lvalue_access_field`, and `gcc_jit_rvalue_access_field`.
- Generated function `test_union(int i)` returning `float`.

## Control Flow
- `create_code` builds a local union `u`, assigns `u.as_int = i`, and returns `u.as_float`.
- `verify_code` calls the JITted function, stores the returned float into a native union, and checks that the reinterpreted integer bits equal the input.

## Dependencies
- Depends on libgccjit aggregate-type APIs and `harness.h`.
- The file comment notes it is quoted in `docs/topics/types.rst`, so it also doubles as a documentation example.

## Integration Points
- Exercises union overlay behavior, complementing struct and bitfield tests.
- Ties documentation examples directly to executable tests.

## Risks
- Float/int bit reinterpretation is ABI-sensitive and intentionally low-level.
- The test relies on matching native and JIT union layout semantics exactly.

## Test/Build Signals
- Runtime pass means the generated function preserves the raw bit pattern across union field access.
- The exported symbol lookup and final integer comparison are the concrete signals.
