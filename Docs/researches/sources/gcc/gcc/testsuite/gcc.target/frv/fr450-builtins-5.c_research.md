# Research: sources/gcc/gcc/testsuite/gcc.target/frv/fr450-builtins-5.c

## Purpose
Test that all accumulator registers are accessible. In practice, `sources/gcc/gcc/testsuite/gcc.target/frv/fr450-builtins-5.c` is a runtime GCC testsuite case for the frv target.

## Important APIs/Data Structures
- Defined functions: `main`.
- Preprocessor macros that generate test surface area: `TEST_ACC, TEST_ACCG, ZERO_ACC`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__MWTACC, __MRDACC, __MWTACCG, __MRDACCG, __MCLRACCA`.

## Control Flow
This testcase has executable control flow: entry starts in `main`, and 6 conditional branch point(s). Helper functions compute reference results, invoke target-sensitive operations, and terminate through `abort()` or `__builtin_abort()` if any observation diverges.

## Dependencies
Direct `dg-options`: `"-mcpu=fr450"`. Runtime validation depends on `abort`/`__builtin_abort` as the failure signal.

## Integration Points
The main integration point is the FR-V backend, especially builtins, media/TLS lowering, and architectural special registers.

## Risks
Runtime oracle tests can fail after legitimate backend changes if edge conditions, vector widths, or calling convention details shift without updating the reference calculation.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-mcpu=fr450"`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
