# Research: sources/gcc/gcc/testsuite/jit.dg/test-version.c
## Purpose
Checks that libgccjit version APIs and feature macro exposure are present and sane.

## Important APIs/Data Structures
Uses compile-time macro guard `LIBGCCJIT_HAVE_gcc_jit_version` and runtime functions `gcc_jit_version_major`, `gcc_jit_version_minor`, and `gcc_jit_version_patchlevel`.

## Control Flow
`create_code` does nothing. `verify_code` asserts that the major version is nonzero and then calls minor and patchlevel accessors, allowing those values to be zero.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This is a lightweight API-surface test for version-reporting support.

## Risks
Missing macro exposure or broken symbol export would fail early. The test is intentionally minimal and does not assert exact version numbers.

## Test/Build Signals
The signal is successful compilation of the macro guard and a nonzero runtime major version.
