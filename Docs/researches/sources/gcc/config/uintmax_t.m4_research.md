# Research: sources/gcc/config/uintmax_t.m4

## Purpose
This file defines `jm_AC_TYPE_UINTMAX_T`, a compatibility macro that ensures GCC’s configure machinery can rely on `uintmax_t` either from system headers or from a fallback typedef-style preprocessor definition. It exists to smooth over older platforms where `<stdint.h>` and `<inttypes.h>` may be absent.

## Important APIs/Data Structures
The macro is exported via `AC_DEFUN([jm_AC_TYPE_UINTMAX_T], ...)`.
It requires two header-detection macros, `jm_AC_HEADER_INTTYPES_H` and `jm_AC_HEADER_STDINT_H`, and conditionally requires `jm_AC_TYPE_UNSIGNED_LONG_LONG`.
Decision state is carried in cache variables `jm_ac_cv_header_inttypes_h`, `jm_ac_cv_header_stdint_h`, and `ac_cv_type_unsigned_long_long`.
It emits either `AC_DEFINE(HAVE_UINTMAX_T, 1, ...)` or `AC_DEFINE_UNQUOTED(uintmax_t, $ac_type, ...)`.

## Control Flow
The macro first forces header checks for `<inttypes.h>` and `<stdint.h>`. If both headers are unavailable, it falls back to choosing a replacement underlying type.
The fallback path requires the unsigned-long-long probe, then selects `unsigned long long` when supported or `unsigned long` otherwise. That chosen token sequence is inserted directly into configuration output under the name `uintmax_t`.
If at least one standard integer header exists, the macro assumes the platform already provides `uintmax_t` and defines `HAVE_UINTMAX_T` instead of synthesizing a replacement.

## Dependencies
This file depends on older gettext-style `jm_` support macros being available in the configure environment.
It uses core Autoconf mechanisms `AC_REQUIRE`, `AC_DEFINE`, and `AC_DEFINE_UNQUOTED`.
Its fallback branch depends indirectly on the compile/link probe from `ulonglong.m4`, since that is where `ac_cv_type_unsigned_long_long` is populated.

## Integration Points
The macro integrates with generated configuration headers that C sources include during GCC or auxiliary library builds.
Downstream code can branch on `HAVE_UINTMAX_T` when it needs to know whether the system headers are trusted, while the fallback `uintmax_t` definition gives code a uniform type name even on legacy systems.
Because the replacement is a preprocessor definition rather than a true typedef in this file, consumers depend on the generated config header being included before uses of `uintmax_t`.

## Risks
The fallback assumes `unsigned long` is acceptable whenever `unsigned long long` is missing. That is a reasonable historical portability choice, but it may narrow the maximum integer width compared with a platform-native `uintmax_t`.
The macro does not independently verify whether a present `<stdint.h>` or `<inttypes.h>` actually declares `uintmax_t`; it trusts the header probes as a proxy.
Using `AC_DEFINE_UNQUOTED` for a type-like macro is conventional in compatibility layers, but it can interact badly with code that expects `uintmax_t` to be a real typedef rather than a macro expansion.

## Test/Build Signals
Positive header-based detection produces `HAVE_UINTMAX_T=1` in configuration output.
Fallback detection produces a `uintmax_t` macro definition bound to either `unsigned long long` or `unsigned long`.
The underlying build signal for the wider fallback type is the cached result `ac_cv_type_unsigned_long_long=yes`; otherwise the configuration degrades to `unsigned long`.
