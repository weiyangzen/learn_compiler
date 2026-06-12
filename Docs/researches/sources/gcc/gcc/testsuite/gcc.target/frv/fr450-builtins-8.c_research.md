# Research: sources/gcc/gcc/testsuite/gcc.target/frv/fr450-builtins-8.c

## Purpose
Test a situation in which an M6 instruction (mdcutssi) and M4 instruction (mqmulhu) can be issued together. In practice, `sources/gcc/gcc/testsuite/gcc.target/frv/fr450-builtins-8.c` is a runtime GCC testsuite case for the frv target.

## Important APIs/Data Structures
- Defined functions: `main`.
- Target-facing builtins, intrinsics, or helper entry points under test: `__MQMULHU, __MDCUTSSI`.

## Control Flow
This testcase has executable control flow: entry starts in `main`, and 1 conditional branch point(s). Helper functions compute reference results, invoke target-sensitive operations, and terminate through `abort()` or `__builtin_abort()` if any observation diverges.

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
