# Research: sources/gcc/gcc/testsuite/jit.dg/test-bitcast.c

## Purpose
This runtime testcase validates libgccjit support for raw bit reinterpretation via `gcc_jit_context_new_bitcast`.

## Important APIs/Data Structures
- Generated function `my_bitcast(float x)` returns an integer representation of the same bits.
- Uses `gcc_jit_context_new_bitcast` rather than arithmetic conversion.
- `verify_code` expects the IEEE-754 bit pattern for `3.141592f` to equal `0x40490FDB`.

## Control Flow
- `create_code` builds a single-parameter, single-return function whose return expression is the bitcast of the input float.
- `verify_code` resolves the symbol, calls it with a known float literal, and checks the returned integer.

## Dependencies
- Depends on libgccjit bitcast support and `harness.h`.
- Assumes the host float representation matches the expected IEEE-754 pattern.

## Integration Points
- Covers a low-level API distinct from normal numeric casts, useful for serialization and intrinsic-heavy workloads.
- Complements `test-cast.c`, which checks value conversion rather than raw bit reinterpretation.

## Risks
- Highly representation-dependent; non-IEEE targets or different `float` formats would invalidate the expected constant.
- Misimplementation could silently produce arithmetic casts instead of bit-level reinterpretation.

## Test/Build Signals
- Runtime pass is the exact integer bit pattern from the generated function.
- Symbol resolution and non-null result checks guard the basic JIT compilation path.
