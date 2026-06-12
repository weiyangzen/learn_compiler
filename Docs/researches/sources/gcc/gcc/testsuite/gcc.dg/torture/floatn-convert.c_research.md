# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/floatn-convert.c

## Purpose
This header is the shared test body for the `_FloatN` family. It is included by width-specific wrappers after defining `WIDTH` and `EXT`, so one source validates many IEC 60559 extended floating-point configurations.

## Important APIs/Data Structures
Important macros include `__STDC_WANT_IEC_60559_TYPES_EXT__`, `_Float16`, `FLT16_MAX`, `FLT16_MANT_DIG`, `FLT16_EPSILON`, `_Float64`, `FLT64_MAX`, `FLT64_MANT_DIG`, `FLT64_EPSILON`, `_Float128`, `FLT128_MAX`, `FLT128_MANT_DIG`, `FLT128_EPSILON`, `_Float32x`, `FLT32X_MAX`, `FLT32X_MANT_DIG`, `FLT32X_EPSILON`, `_Float64x`, `FLT64X_MAX`, `FLT64X_MANT_DIG`, `FLT64X_EPSILON`, `_Float128x`, `FLT128X_MAX`, `FLT128X_MANT_DIG`, `FLT128X_EPSILON`, `CONCATX`, `CONCAT`, `DO_TEST`, `DO_TEST1`; they synthesize the active scalar type, constants, builtin spellings, and sometimes type-generic entry points. Key functions and globals are `main` and any volatile fixtures used to block over-folding. Functions: `main`. Macros: `__STDC_WANT_IEC_60559_TYPES_EXT__`, `_Float16`, `FLT16_MAX`, `FLT16_MANT_DIG`, `FLT16_EPSILON`, `_Float64`, `FLT64_MAX`, `FLT64_MANT_DIG`, `FLT64_EPSILON`, `_Float128`.

## Control Flow
Control flow is template-driven: wrapper files define the active format, include this header, and then execute a linear sequence of arithmetic, classification, conversion, or comparison checks that abort on any mismatch.

## Dependencies
Direct includes: `float.h`.

## Integration Points
Integration points are the wrapper translation units such as `float16-*.c`, `float32-*.c`, `float64-*.c`, `float128-*.c`, and their `x` extensions, plus target options like `dg-add-options float128` that decide whether the instantiated test can run. Relevant DejaGnu hooks include `dg-do run `, `dg-options "" `, `dg-add-options float16 `, `dg-add-options float32 `, `dg-add-options float64 `, `dg-add-options float128 `, `dg-add-options float32x `, `dg-add-options float64x `.

## Risks
The key risks are width-specific ABI differences, backend support gaps for `_FloatN` builtins, and hidden constant-folding assumptions that only hold for one format or runtime library.

## Test/Build Signals
This file is exercised in `run` mode. Signals come from wrapper-level `dg-do run` directives, `dg-require-effective-target` runtime support checks, and the fact that failures surface as `abort` in the instantiated translation unit rather than as standalone diagnostics in this header.
