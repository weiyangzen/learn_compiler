# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stringop-chk-9.c

## Purpose
Stresses fortified string and memory builtins, especially how GCC computes destination bounds and emits compile-time overflow diagnostics. File banner: Verify that none of the string function calls below triggers a warning.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin___stpncpy_chk`, `__builtin___strncpy_chk`, `__builtin_object_size`, `__builtin_stpncpy`, `__builtin_strncpy`. Locally defined functions that encode the testcase: `test_stpncpy_const_nowarn`, `test_strncpy_const_nowarn`, `test_stpncpy_chk_const_nowarn`, `test_strncpy_chk_const_nowarn`, `test_stpncpy_range_nowarn`, `test_strncpy_range_nowarn`, `test_stpncpy_chk_range_nowarn`, `test_strncpy_chk_range_nowarn`, `test_stpncpy_const_warn`, `test_strncpy_const_warn`, and 6 more. Key macros: `bos`. Important types or aggregates: `struct S`.

## Control Flow
Control flow is organized through helper routines such as `test_stpncpy_const_nowarn`, `test_strncpy_const_nowarn`, `test_stpncpy_chk_const_nowarn`, `test_strncpy_chk_const_nowarn`, `test_stpncpy_range_nowarn`, and 11 more that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -Wstringop-overflow -ftrack-macro-expansion=0`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin___stpncpy_chk`, `__builtin___strncpy_chk`, `__builtin_object_size`, `__builtin_stpncpy`, `__builtin_strncpy`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -Wstringop-overflow -ftrack-macro-expansion=0`. Inline expectations record 8 warnings, 0 errors, 0 final scans, and 0 skip directives. 8 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
