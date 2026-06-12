# Research: sources/gcc/gcc/realmpfr.cc

## Purpose
`realmpfr.cc` implements conversions between GCC's internal floating-point constant representation and MPFR. It is a narrow interoperability layer that lets the compiler use MPFR for high-precision math while preserving GCC's target-aware `REAL_VALUE_TYPE` format model.

## Important APIs/Data Structures
- `mpfr_from_real`: exports `REAL_VALUE_TYPE` into an initialized `mpfr_t`.
- `real_from_mpfr` overload taking `const real_format *`: imports an MPFR value into GCC internal form, using the supplied format for NaN construction.
- `real_from_mpfr` overload taking `tree`: derives the target format from `TYPE_MODE (type)` and forwards to the format-based overload.
- Uses `dconstinf`, `real_value_negate`, `real_nan`, `real_to_hexadecimal`, and `real_from_string` from GCC's real-value subsystem.

## Control Flow
`mpfr_from_real` first handles the exceptional classes directly: infinities map to `mpfr_set_inf`, NaNs map to `mpfr_set_nan`. Finite values are rendered with `real_to_hexadecimal` into a small stack buffer and then parsed by `mpfr_set_str`, using hexadecimal text as the interchange format.

`real_from_mpfr` in the opposite direction first handles `mpfr_inf_p` and `mpfr_nan_p`. Infinities become `dconstinf` with optional negation; NaNs are created with `real_nan`. Finite values use `mpfr_get_str` in base 16, adjust the exponent from MPFR's `mantissa * 16^exp` convention to GCC's expected `mantissa * 2^exp`, format a hexadecimal floating literal string, free the MPFR string, and parse it with `real_from_string`. The `tree` overload is only a convenience dispatcher for format selection.

## Dependencies
- GCC headers: `tree.h`, `stor-layout.h`, and `realmpfr.h`.
- MPFR runtime APIs such as `mpfr_set_inf`, `mpfr_set_nan`, `mpfr_set_str`, `mpfr_get_str`, `mpfr_free_str`, and predicates like `mpfr_inf_p`.
- GCC real-value utilities from `real.h`/`real.cc`.

## Integration Points
- Sits between GCC constant-folding code and MPFR-powered algorithms.
- Depends on target mode information through `REAL_MODE_FORMAT (TYPE_MODE (type))`.
- Reuses GCC's existing string parser/formatter instead of inventing a second binary conversion path, which keeps semantics aligned with the rest of the compiler.

## Risks
- Conversion is string-mediated rather than bit-exact structure-to-structure translation, so correctness depends on both sides agreeing on hexadecimal float syntax.
- The fixed `char buf[128]` requires exponent and mantissa text to remain within asserted limits.
- NaN payload/signaling details are collapsed into `real_nan`, so subtle MPFR NaN metadata may not survive round-trips.
- The import path assumes `real_from_string` can faithfully reparse the generated literal in the desired target format.

## Test/Build Signals
- Uses `gcc_assert` to enforce that MPFR string conversion succeeded and that the generated mantissa text fits the local buffer.
- Requires MPFR support in the build and linkage against the configured math libraries.
- No direct tests live in the file; validation comes from GCC constant-folding tests, floating-point torture coverage, and bootstrap comparisons.
