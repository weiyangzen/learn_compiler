# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/floatn-tg.h

## Purpose
This header is the shared test body for the `_FloatN` family. It is included by width-specific wrappers after defining `WIDTH` and `EXT`, so one source validates many IEC 60559 extended floating-point configurations.

## Important APIs/Data Structures
Important macros include `__STDC_WANT_IEC_60559_TYPES_EXT__`, `CONCATX`, `CONCAT`, `CONCAT3`, `CONCAT4`, `TYPE`, `CST`, `TRUE_MIN`, `TYPE`, `CST`, `TRUE_MIN`; they synthesize the active scalar type, constants, builtin spellings, and sometimes type-generic entry points. Key functions and globals are `main` and any volatile fixtures used to block over-folding. Functions: `main`. Macros: `__STDC_WANT_IEC_60559_TYPES_EXT__`, `CONCATX`, `CONCAT`, `CONCAT3`, `CONCAT4`, `TYPE`, `CST`, `TRUE_MIN`, `TYPE`, `CST`. Builtin surface: `__builtin_inf`, `__builtin_nan`, `__builtin_signbit`, `__builtin_isfinite`, `__builtin_isinf`, `__builtin_isnan`, `__builtin_isnormal`, `__builtin_islessequal`, `__builtin_isless`, `__builtin_isgreaterequal`, `__builtin_isgreater`, `__builtin_islessgreater`.

## Control Flow
Control flow is template-driven: wrapper files define the active format, include this header, and then execute a linear sequence of arithmetic, classification, conversion, or comparison checks that abort on any mismatch.

## Dependencies
Direct includes: `float.h`.

## Integration Points
Integration points are the wrapper translation units such as `float16-*.c`, `float32-*.c`, `float64-*.c`, `float128-*.c`, and their `x` extensions, plus target options like `dg-add-options float128` that decide whether the instantiated test can run.

## Risks
The key risks are width-specific ABI differences, backend support gaps for `_FloatN` builtins, and hidden constant-folding assumptions that only hold for one format or runtime library.

## Test/Build Signals
This file is exercised in `unspecified` mode. Signals come from wrapper-level `dg-do run` directives, `dg-require-effective-target` runtime support checks, and the fact that failures surface as `abort` in the instantiated translation unit rather than as standalone diagnostics in this header.
