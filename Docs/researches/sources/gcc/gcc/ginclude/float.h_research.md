# Research: sources/gcc/gcc/ginclude/float.h

## Purpose
This is GCC's implementation of the standard `<float.h>` header. It exposes floating-point model properties by mapping language-standard macro names to compiler predefined macros and by conditionally enabling newer C and TS 18661 / IEC 60559 extensions.

## Important APIs/Data Structures
- Core scalar macros: `FLT_RADIX`, `FLT_MANT_DIG`, `FLT_DIG`, `FLT_MIN_EXP`, `FLT_MAX`, `FLT_EPSILON`, `FLT_MIN`, and the `DBL_` / `LDBL_` variants.
- C99/C11/C23 additions: `FLT_EVAL_METHOD`, `DECIMAL_DIG`, `FLT_DECIMAL_DIG`, `FLT_TRUE_MIN`, `FLT_NORM_MAX`, `FLT_IS_IEC_60559`, `INFINITY`, `NAN`, signaling-NaN macros.
- TS 18661 `_FloatN` / `_FloatNx` families such as `FLT16_*`, `FLT32_*`, `FLT64_*`, `FLT128_*`, gated on target predefined support macros.

## Control Flow
There is no runtime control flow. The header is entirely preprocessor-driven: it undefines any prior values, redefines them from `__FLT_*__`/`__DBL_*__`/`__LDBL_*__`, and conditionally exposes newer features based on `__STDC_VERSION__`, `__cplusplus`, `__STDC_WANT_IEC_60559_TYPES_EXT__`, and related feature-test macros.

## Dependencies
It depends almost entirely on compiler predefined macros and builtins such as `__builtin_inff`, `__builtin_nanf`, and `_FloatN` support macros. It does not include other headers in this file.

## Integration Points
This header is part of GCC's installed runtime headers and is consumed by user C/C++ code. Within the compiler source tree it also acts as a compatibility layer between frontend language standards and target-specific floating-point capabilities.

## Risks
Correctness depends on the compiler predefining a coherent set of floating macros for the active target and language mode. Feature-test combinations can materially change the macro surface, especially around `FLT_EVAL_METHOD` and `_FloatN` families, so consumers that assume one dialect can miscompile or fail to build under another.

## Test/Build Signals
Strong build signals come from standard library conformance tests, target-specific floating-point tests, and preprocessing checks under multiple `-std=` modes. The large amount of conditional compilation makes cross-target and cross-standard coverage important.
