# Research: sources/gcc/gcc/testsuite/gcc.target/i386/xorps.c

## Purpose
- Checks that vector sign/zeroing idioms are recognized and emitted as `xorps` or related forms instead of longer move or load sequences.

## Important APIs/Data Structures
- Defines the executable test surface in `_mm_mul_ps, _mm_sub_ps, POW_FUNC` and related helper routines.
- Important compiler-exposed entry points are `__builtin_ia32_mulps, __builtin_ia32_subps, __builtin_ia32_xorps, _size, _mm_mul_ps, _mm_sub_ps, _FUNC`; these are the operations the test is really gating.
- Data representation relies on local typedefs/aggregate wrappers that shape the test data layout.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-Os -msse2`, which narrows the backend path under test.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-Os -msse2`.
