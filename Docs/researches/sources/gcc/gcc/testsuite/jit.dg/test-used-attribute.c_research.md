# Research: sources/gcc/gcc/testsuite/jit.dg/test-used-attribute.c
## Purpose
Checks that the `used` function attribute preserves an internal helper in emitted assembly even when optimization would otherwise inline or remove it.

## Important APIs/Data Structures
Uses helper `create_function` to emit constant-return internal functions, applies `gcc_jit_function_add_attribute(..., GCC_JIT_FN_ATTRIBUTE_USED)` to `not_removed`, and emits exported `foo` that calls both helpers. Optimization is forced to `-O2`.

## Control Flow
`create_code` creates `not_removed` with the `used` attribute, creates `removed` without it, emits `foo` that sums both calls, and returns the result. The test relies on compile-to-assembler output rather than runtime execution.

## Dependencies
Depends on `libgccjit.h` and `harness.h`, with `x86_64` targeting and assembler output checks.

## Integration Points
This is another attribute-to-backend preservation test, specifically for symbol retention under optimization.

## Risks
The optimizer may inline or drop internal functions unless metadata is propagated correctly. As with the `noinline` test, target-specific assembler naming conventions affect robustness.

## Test/Build Signals
The assembler must exist, retain `not_removed` and `foo`, and omit the plain `removed` helper symbol, with separate scan patterns for Darwin and non-Darwin.
