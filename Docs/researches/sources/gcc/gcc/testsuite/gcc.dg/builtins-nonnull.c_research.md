# Research: sources/gcc/gcc/testsuite/gcc.dg/builtins-nonnull.c

## Purpose
Covers recognition, folding, diagnostics, or code generation for GCC builtins; each numbered testcase targets a narrow regression or builtin family. File banner: Bzero is not declared attribute nonnull (maybe it should be?) but it's transformed into a call to memset() which is.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin___fprintf_chk`, `__builtin___memcpy_chk`, `__builtin___memmove_chk`, `__builtin___mempcpy_chk`, `__builtin___memset_chk`, `__builtin___printf_chk`, `__builtin___snprintf_chk`, `__builtin___sprintf_chk`, `__builtin___stpcpy_chk`, `__builtin___stpncpy_chk`, and 33 more. Locally defined functions that encode the testcase: `null`, `test_memfuncs`, `test_memfuncs_chk`, `test_strfuncs`, `test_strfuncs_chk`, `test_stdio_funcs`, `test_stdio_funcs_chk`. Key macros: `va_list`, `T`, `bzero`, `memcpy`, `memmove`, `mempcpy`, `memset`, `strcat`, and 18 more. Important types or aggregates: `FILE`, `struct FILE`.

## Control Flow
Control flow is organized through helper routines such as `test_memfuncs`, `test_memfuncs_chk`, `test_strfuncs`, `test_strfuncs_chk`, `test_stdio_funcs`, and 1 more that encode the cases GCC must accept, reject, or optimize.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. It uses default testsuite driver options unless target-specific directives override them.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin___fprintf_chk`, `__builtin___memcpy_chk`, `__builtin___memmove_chk`, `__builtin___mempcpy_chk`, `__builtin___memset_chk`, `__builtin___printf_chk`, `__builtin___snprintf_chk`, `__builtin___sprintf_chk`, and 35 more. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `"compile"` with options `default options`. Inline expectations record 73 warnings, 0 errors, 0 final scans, and 0 skip directives. 73 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
