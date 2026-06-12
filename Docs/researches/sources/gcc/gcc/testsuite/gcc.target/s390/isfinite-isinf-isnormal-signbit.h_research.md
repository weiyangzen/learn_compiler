# Research: sources/gcc/gcc/testsuite/gcc.target/s390/isfinite-isinf-isnormal-signbit.h

## Purpose
This file is a GCC testsuite header fixture named `isfinite-isinf-isnormal-signbit.h` under `sources/gcc/gcc/testsuite/gcc.target/s390`. It exists to be included by sibling tests rather than compiled as a standalone case. Its main purpose is to lock down the shared signbit helper macros and declarations used by multiple S/390 floating-point tests. Most of the interesting surface is macro-generated via `SIGNBIT`, `ISFINITE`, `ISINF`, `ISNORMAL`.

## Important APIs/data structures
The builtin surface is `__builtin_signbit`, `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnormal`. Macro-generated API or testcase scaffolding comes from `SIGNBIT(T, U)`, `SIGNBIT(long double, long_double)`, `SIGNBIT(_Decimal128, _Decimal128)`, `ISFINITE(T, U)`, `ISFINITE(long double, long_double)`, `ISFINITE(_Decimal128, _Decimal128)`, `ISINF(T, U)`, `ISINF(long double, long_double)`, `ISINF(_Decimal128, _Decimal128)`, `ISNORMAL(T, U)`, `ISNORMAL(long double, long_double)`, `ISNORMAL(_Decimal128, _Decimal128)`. Supporting local macros include `SIGNBIT`, `ISFINITE`, `ISINF`, `ISNORMAL`.

## Control flow
The header contributes shared declarations, macros, or helper bodies; including translation units provide the surrounding harness and observable checks. Macro expansion through `SIGNBIT`, `ISFINITE`, `ISINF`, `ISNORMAL` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 4 `return` site(s).

## Dependencies
The file has no standalone test action of its own; build mode and target gating are inherited from the translation units that include it.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Builtins such as `__builtin_signbit`, `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnormal` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Because the file is a header fixture, its integration surface is indirect: changing it alters multiple includers at once.

## Risks
Because this file is shared rather than standalone, a small edit can fan out into many sibling tests and create nonlocal breakage.

## Test/build signals
The file relies on the default testsuite build path with no additional signal beyond successful processing.
