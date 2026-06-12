# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stringop-chk-5.c

## Purpose
Stresses fortified string and memory builtins, especially how GCC computes destination bounds and emits compile-time overflow diagnostics. File banner: Test exercising -Wstringop-overflow warnings.

## Important APIs/Data Structures
Builtin entry points under test: `__builtin_malloc`, `__builtin_offsetof`. Locally defined functions that encode the testcase: `range`, `test_memop_warn_local`, `test_memop_warn_alloc`, `test_memop_nowarn`, `test_memop_nowarn_arg`, `test_stringop_warn`, `test_stringop_nowarn`. Key macros: `offsetof`, `offsetfrom`. Important types or aggregates: `size_t`, `struct A`, `struct B`, `struct is`, `struct C`, `struct D`.

## Control Flow
Control flow is organized through helper routines such as `test_memop_warn_local`, `test_memop_warn_alloc`, `test_memop_nowarn`, `test_memop_nowarn_arg`, `test_stringop_warn`, and 1 more that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-O2 -Wstringop-overflow=1 -Wno-array-bounds`.

## Integration Points
It integrates directly with GCC builtin recognition for `__builtin_malloc`, `__builtin_offsetof`. The harness judges success from diagnostics or execution outcome without extra artifact scans.

## Risks
This file is sensitive to wording and placement of diagnostics; legitimate compiler refactors can break the test if messages or warning timing shift.

## Test/Build Signals
Harness mode is `compile` with options `-O2 -Wstringop-overflow=1 -Wno-array-bounds`. Inline expectations record 27 warnings, 0 errors, 0 final scans, and 0 skip directives. 27 expected warning annotations, 0 expected error annotations, and 0 `dg-final` post-checks are embedded in the source.
