# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/memcpy-ax.h

## Purpose
This header supplies a tiny portability helper for GCC torture tests rather than defining a standalone testcase entry point. It supports memory intrinsic expansion and alias-safe data movement by normalizing host-library behavior behind inline glue that included tests can rely on. The active surface centers on main.

## Important APIs/Data Structures
- Defined functions or harness entry points: main.
- Preprocessor controls used to steer the testcase: MEMCPY_DEFINE_ONE, MEMCPY_DEFINE_ONE_ALIGN_OFFSET, MEMCPY_DEFINE_ONE_ALIGN, MEMCPY_CHECK_ONE, MEMCPY_CHECK_ONE_ALIGN_OFFSET, MEMCPY_CHECK_ONE_ALIGN.
- Typedefs that shape ABI or precision assumptions: int08_t, int16_t, int32_t, int64_t.
- File-scope variables that carry expected values or side effects: a1_t, a2_t, a4_t, a8_t, src.
- Compiler builtins referenced directly: __builtin_memcpy, __builtin_abort.
- Attributes that constrain optimization or call lowering: mode (QI, mode (HI, mode (SI, mode (DI, noinline.

## Control Flow
Execution reaches the interesting path through main. Visible control constructs include 3 `if`, 3 `for`, 2 `while`, 1 `return`. Inline assembly memory barriers are used to block constant propagation and force runtime evaluation.

## Dependencies
- Compiler-provided builtin entry points: __builtin_memcpy, __builtin_abort.
- The header depends on the host C library exposing `tmpnam`, then normalizes the returned path for cross-platform tests.

## Integration Points
This header is integrated by sibling torture tests that need a stable temporary-name helper without copying host-specific path cleanup logic. `main` or `main_test` provides the harness entry boundary, with helper routines partitioning specific optimization or runtime checks.

## Risks
- Most checks are extremely compact, so small optimizer or libc-behavior changes can flip the outcome without leaving much diagnostic context beyond `abort()`.

## Test/Build Signals
- Harness mode is implicit from the `gcc.c-torture/execute` directory and the presence of a runtime-style entry point.
- Failure is signaled through `abort()`, so the testcase is pass/fail with little intermediate output.
