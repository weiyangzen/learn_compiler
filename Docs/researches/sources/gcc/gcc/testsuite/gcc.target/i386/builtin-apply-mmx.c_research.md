# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin-apply-mmx.c

## Purpose
This file is a run-time GCC i386 testsuite case that exercises runtime validation for __builtin_apply. The substantive entry points are `foo`, `bar`, and `mmx_test`.

## Important APIs/Data Structures
Functions defined here: `foo`, `bar`, and `mmx_test`. Key builtins/intrinsics: `__builtin_apply`, `__builtin_apply_args`, and `__builtin_return`.

## Control Flow
The file flows through `foo`, `bar`, and `mmx_test`. The actual validation lives in `mmx_test`, which is typically reached through a helper harness or target gate. Most failure paths terminate via `abort`/`__builtin_abort`, so any mismatch becomes an immediate test failure.

## Dependencies
Direct includes: `mmx-check.h`. Key compiler flags come from DejaGnu options such as `"-O2 -mmmx -fgnu89-inline"`. Target availability depends on effective-target checks: `ia32`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `mmx-check.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests.

## Risks
Runtime coverage is feature-dependent, so unsupported hosts effectively skip the behavioral path and can hide regressions until suitable hardware is used. This case also probes fragile ABI behavior around register save/restore, which is historically sensitive to calling-convention and target-mode changes.

## Test/Build Signals
Mode: `run { xfail { ! *-*-darwin*`. Build flags: `"-O2 -mmmx -fgnu89-inline"`. Execution/availability gates: `ia32`.
