# Research: sources/gcc/gcc/config/rs6000/rs6000-linux.cc

## Purpose
This file implements Linux-specific RS/6000 target hooks related to floating-point environment support and expected libm accuracy. It is a small OS-policy layer that overrides generic defaults when the target uses glibc on PowerPC.

## Important APIs and data structures
The exported hooks are:
- `rs6000_linux_float_exceptions_rounding_supported_p`
- `rs6000_linux_libm_function_max_error`

There are no local structs or persistent data structures. The code operates entirely through GCC target options, machine modes, and the `combined_fn`-style function code values represented here as the `cfn` parameter with `CASE_CFN_*` dispatch macros.

## Control flow
`rs6000_linux_float_exceptions_rounding_supported_p` is a simple policy decision. If `OPTION_GLIBC` is set, it returns true even for software floating point because glibc supplies the required exception and rounding-mode support; otherwise it falls back to `TARGET_HARD_FLOAT`.

`rs6000_linux_libm_function_max_error` first checks for glibc. Under glibc it computes a rounding-math penalty (`rnd = 4` when `flag_rounding_math` is enabled) and then overrides error bounds for a small set of functions and mode combinations:
- `sqrt` on non-boundary composite modes,
- `cos` on `SFmode` and on non-boundary composite modes,
- `sin` on non-boundary composite modes.

If no special case matches, it delegates to `glibc_linux_libm_function_max_error`. Without glibc, it delegates to `default_libm_function_max_error`.

## Dependencies
This file depends on generic target hooks, tree/mode definitions, and the `case-cfn-macros.h` macro set that expands the recognized builtin/libm function codes.

It also depends on libm-accuracy support functions provided elsewhere in GCC, specifically `glibc_linux_libm_function_max_error` and `default_libm_function_max_error`, plus target option state such as `OPTION_GLIBC`, `TARGET_HARD_FLOAT`, and `flag_rounding_math`.

## Integration points
The integration point is the target hook table for Linux on RS/6000. GCC middle-end math optimizers and diagnostics consult these hooks when determining whether floating-point exception/rounding behavior is supported and what maximum error is acceptable for transformed libm calls.

This makes the file relevant to constant folding, math builtin expansion, and optimization legality around `-frounding-math` and accuracy-sensitive transformations.

## Risks
Although small, the file encodes user-visible numerical policy. Wrong answers here can cause either missed optimizations or unsound math transformations.

The glibc-only branches assume the libc capability model stays stable. If glibc behavior changes, or if another libc offers similar guarantees but does not set the same option path, these hooks may under-report support or accuracy.

The hardcoded special cases for `sqrt`, `sin`, and `cos` are selective; changes in GCC’s internal function-code taxonomy or mode handling could leave the overrides stale.

## Test/build signals
The build signal is straightforward compilation as part of the Linux/PowerPC target variant.

Behavioral validation should come from math-optimization tests that exercise:
- `TARGET_FLOAT_EXCEPTIONS_ROUNDING_SUPPORTED_P` under glibc and non-glibc configurations,
- `TARGET_LIBM_FUNCTION_MAX_ERROR` for `sqrt`, `sin`, and `cos` in scalar and composite modes,
- `-frounding-math` effects on reported error bounds,
- regression tests that verify optimization decisions remain conservative where required.
