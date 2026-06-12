# Research: sources/gcc/config/ulonglong.m4

## Purpose
This file defines `jm_AC_TYPE_UNSIGNED_LONG_LONG`, a configure-time probe for whether the compiler and linker accept the `unsigned long long` type and basic operations on it. It is a low-level portability helper used by other macros that need a widest-available unsigned integer type.

## Important APIs/Data Structures
The exported macro is `jm_AC_TYPE_UNSIGNED_LONG_LONG`.
The probe result is cached in `ac_cv_type_unsigned_long_long`.
If successful, the macro emits `HAVE_UNSIGNED_LONG_LONG` through `AC_DEFINE`.
The test program exercises declaration, shifts, division, and modulo on `unsigned long long` values to prove usable support rather than mere parsing.

## Control Flow
The macro wraps its probe in `AC_CACHE_CHECK`, then runs `AC_TRY_LINK` with a short program fragment. The declaration section introduces an `unsigned long long` variable and a shift count; the body performs several arithmetic and bitwise operations and returns their combined result.
If the test links successfully, the cache variable is set to `yes`; otherwise it becomes `no`.
After the cached probe, the macro defines `HAVE_UNSIGNED_LONG_LONG` only on success.

## Dependencies
The file depends on standard Autoconf interfaces, especially `AC_DEFUN`, `AC_CACHE_CHECK`, `AC_TRY_LINK`, and `AC_DEFINE`.
It assumes a C compiler and linker are already configured sufficiently for link tests.
There are no dependencies on GCC-specific helper macros in this file itself.

## Integration Points
This macro is a building block for broader compatibility probes, notably `jm_AC_TYPE_UINTMAX_T` in `uintmax_t.m4`.
The produced `HAVE_UNSIGNED_LONG_LONG` symbol allows C sources or later configuration logic to prefer the wider type when available.
The cache variable also enables later macros to make decisions without rerunning the link test.

## Risks
The macro uses `AC_TRY_LINK`, which is an older Autoconf idiom. In a modernized build system this might be stylistically outdated, though still functionally meaningful in legacy configure flows.
Because the probe is link-based, it cannot run in environments where the compiler can parse the type but the configure stage is prevented from linking test executables.
The test checks a representative set of operations, but it still reduces type support to a binary yes/no outcome and does not capture edge cases such as ABI quirks or warnings-only issues.

## Test/Build Signals
The definitive signal is the cached result `ac_cv_type_unsigned_long_long`.
On success, generated configuration headers contain `HAVE_UNSIGNED_LONG_LONG 1`.
On failure, dependent portability macros must fall back to narrower integer types.
