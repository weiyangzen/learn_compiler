# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stringop-chk-4.c

## Purpose
Stresses fortified string and memory builtins, especially how GCC computes destination bounds and emits compile-time overflow diagnostics. File banner: Test exercising buffer overflow warnings emitted for raw memory and string manipulation builtins involving ranges of sizes and strings of varying lengths.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin___strcpy_chk`, `__builtin___strncat_chk`, `__builtin_object_size`, `__builtin_strcpy`. Locally defined functions that encode the testcase: `unsigned_range`, `signed_range`, `test_memcpy_range`, `test_mempcpy_range`, `test_memset_range`, `test_bzero_range`, `test_strcat_range`, `test_strcpy`, `test_strcpy_range`, `test_strncat_range`, and 3 more. Key macros: `INT_MAX`, `PTRDIFF_MAX`, `SIZE_MAX`, `memcpy`, `mempcpy`, `memset`, `bzero`, `strcat`, and 7 more. Important types or aggregates: `ptrdiff_t`, `size_t`, `struct A`.

## Control Flow
Control flow is organized through helper routines such as `test_memcpy_range`, `test_mempcpy_range`, `test_memset_range`, `test_bzero_range`, `test_strcat_range`, and 6 more that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -ftrack-macro-expansion=0`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin___strcpy_chk`, `__builtin___strncat_chk`, `__builtin_object_size`, `__builtin_strcpy`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -ftrack-macro-expansion=0`. Inline expectations record 70 warnings, 0 errors, 0 final scans, and 0 skip directives. 70 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
