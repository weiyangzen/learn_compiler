# Research: sources/gcc/libgcc/dfp-bit.h

## Purpose
`dfp-bit.h` is the configuration header that turns `dfp-bit.c` into many different decimal floating-point entry points. It maps compile-time selectors to concrete C types, decNumber APIs, ABI symbol names, and optional exception behavior.

## Important APIs/data structures
- Defines `DFP_C_TYPE`, `IEEE_TYPE`, `HOST_TO_IEEE`, `IEEE_TO_HOST`, `TO_INTERNAL`, `TO_ENCODED`, `FROM_STRING`, and `TO_STRING` from `WIDTH`.
- Defines `WIDTH_TO`-dependent destination macros for decimal-to-decimal conversions.
- Defines `INT_KIND` and `BFP_KIND` families to select integer and binary-float conversion support, including format strings and parser functions.
- Declares symbol-name macros such as `DFP_ADD`, `DFP_SUB`, `DFP_MULTIPLY`, `DFP_DIVIDE`, `DFP_EQ`, `DFP_TO_DFP`, `INT_TO_DFP`, `DFP_TO_INT`, `BFP_TO_DFP`, and `DFP_TO_BFP`.

## Control flow
- There is no runtime control flow; this file is entirely preprocessor-driven.
- The header first classifies long-double format support, then derives width-specific decimal types, then layers destination-type, integer-kind, and binary-float-kind logic.
- It ends by choosing the concrete decNumber headers and symbol names that `dfp-bit.c` will use for the current compilation unit.

## Dependencies
- Includes `<float.h>`, `<fenv.h>`, `decRound.h`, `decExcept.h`, GCC target headers, and later the decNumber format headers selected by `WIDTH`.
- Assumes compiler-provided macros such as `__LDBL_MANT_DIG__`, `LDBL_MANT_DIG`, `ENABLE_DECIMAL_BID_FORMAT`, and various `L_*` selectors.
- Optionally depends on target hooks like `DFP_INIT_ROUNDMODE`, `DFP_EXCEPTIONS_ENABLED`, and `DFP_HANDLE_EXCEPTIONS`.

## Integration points
- This header is the contract between GCC’s build system and `dfp-bit.c`; each object file gets its exported ABI solely from these macros.
- It bridges GCC decimal runtime naming with decNumber’s internal API names and with host libc float parsing/formatting functions.
- Targets can customize exception delivery and decimal encoding strategy without editing `dfp-bit.c`.

## Risks
- Misconfigured width or mode macros can silently bind the wrong ABI symbol names or conversion helpers.
- The `INT_FMT` and `CAST_FOR_FMT` comments explicitly assume ILP32/LP64-like layouts, so unusual ABI models are sensitive.
- Exception macros are flexible but easy to miswire, which can lead to operations that compute correctly yet fail to report floating exceptions.

## Test/build signals
- Correctness is mostly visible at compile time: invalid `WIDTH` values trigger errors, and unsupported long-double combinations exclude certain conversions.
- Successful builds should produce the expected libgcc symbols for every requested `L_*` combination.
- Regression signals include symbol-name mismatches, missing decNumber headers, and failures in decimal conversion runtime tests.
