# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/floatn-builtin.h

## Purpose
This header is the shared test body for the `_FloatN` family. It is included by width-specific wrappers after defining `WIDTH` and `EXT`, so one source validates many IEC 60559 extended floating-point configurations.

## Important APIs/Data Structures
Important macros include `CONCATX`, `CONCAT`, `CONCAT3`, `CONCAT4`, `TYPE`, `CST`, `FN`, `TYPE`, `CST`, `FN`; they synthesize the active scalar type, constants, builtin spellings, and sometimes type-generic entry points. Key functions and globals are `main` and any volatile fixtures used to block over-folding. Functions: `main`. Macros: `CONCATX`, `CONCAT`, `CONCAT3`, `CONCAT4`, `TYPE`, `CST`, `FN`, `TYPE`, `CST`, `FN`. Builtin surface: `__builtin_inf`, `__builtin_huge_val`, `__builtin_nan`, `__builtin_nans`, `__builtin_fabs`, `__builtin_copysign`, `__builtin_acosh`, `__builtin_acos`, `__builtin_asinh`, `__builtin_asin`, `__builtin_atanh`, `__builtin_atan`.

## Control Flow
Control flow is template-driven: wrapper files define the active format, include this header, and then execute a linear sequence of arithmetic, classification, conversion, or comparison checks that abort on any mismatch.

## Dependencies
This translation unit is mostly self-contained and depends on GCC builtin handling plus the standard headers it includes.

## Integration Points
Integration points are the wrapper translation units such as `float16-*.c`, `float32-*.c`, `float64-*.c`, `float128-*.c`, and their `x` extensions, plus target options like `dg-add-options float128` that decide whether the instantiated test can run.

## Risks
The key risks are width-specific ABI differences, backend support gaps for `_FloatN` builtins, and hidden constant-folding assumptions that only hold for one format or runtime library.

## Test/Build Signals
This file is exercised in `unspecified` mode. Signals come from wrapper-level `dg-do run` directives, `dg-require-effective-target` runtime support checks, and the fact that failures surface as `abort` in the instantiated translation unit rather than as standalone diagnostics in this header.
