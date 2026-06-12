# Research: sources/gcc/gcc/testsuite/c-c++-common/opaque-vector.c

## Purpose
This test probes GCC support for opaque vector typing extensions, using a minimal declaration pattern to verify parsing, type formation, and any target-specific constraints encoded by the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `f`, `T`, `T_TEST`.
- Preprocessor helpers: `B_TEST`, `T_TEST`, `T`, `SIZEOF_MAXINT`.

## Control Flow
The source is split across 3 functions (f, T, T_TEST), each modeling a separate test case or helper path.

## Dependencies
- The source is largely self-contained and depends primarily on the GCC testsuite harness plus whatever target capability checks are encoded in its `dg-*` directives.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- The main build signal is whether GCC accepts the file under the encoded options and target conditions; no extra runtime or artifact scan is defined here.
