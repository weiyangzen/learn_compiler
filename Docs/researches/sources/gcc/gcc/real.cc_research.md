# Research: sources/gcc/gcc/real.cc

## Purpose

This file implements GCC’s software floating-point core for `REAL_VALUE_TYPE`. It provides normalized internal arithmetic, parsing, formatting, rounding, integer conversion, nextafter-style stepping, cached mathematical constants, and encoding/decoding against many target floating-point formats, including IEEE binary, IBM extended, VAX, decimal FP, half, and bfloat variants.

## Important APIs/Data Structures

- Internal representation helpers:
  - class-like data use centers on `REAL_VALUE_TYPE` and `real_format`
  - primitive helpers include `get_zero`, `get_inf`, `get_canonical_qnan`, `normalize`, `sticky_rshift_significand`, `add_significands`, `sub_significands`, `div_significands`, and bit setters/testers for the significand
- Arithmetic/comparison front doors:
  - `real_arithmetic`
  - `real_value_negate`
  - `real_value_abs`
  - `real_equal`, `real_less`, `real_compare`
  - `real_ldexp`, `real_nextafter`
  - rounding helpers `real_trunc`, `real_floor`, `real_ceil`, `real_round`, `real_roundeven`
- Conversion/serialization APIs:
  - `real_to_integer` overloads
  - `real_to_decimal_for_mode`, `real_to_decimal`, `real_to_hexadecimal`
  - `real_from_string`, `real_from_string2`, `real_from_string3`
  - `real_from_integer`
  - `real_convert`, `real_value_truncate`, `exact_real_truncate`
  - `real_to_target`, `real_from_target`
- Format tables and codecs:
  - binary formats such as `ieee_single_format`, `ieee_double_format`, `ieee_quad_format`, `ieee_extended_*`, `ibm_extended_format`, `vax_*`, `ieee_half_format`, `arm_half_format`, `arm_bfloat_half_format`
  - decimal formats `decimal_single_format`, `decimal_double_format`, `decimal_quad_format`
  - `real_internal_format` for GCC’s own arithmetic domain
- Policy/query helpers:
  - `real_is*` predicates
  - `exact_real_inverse`
  - `real_can_shorten_arithmetic`
  - `significand_size`, `real_hash`
  - `HONOR_NANS`, `HONOR_SNANS`, `HONOR_INFINITIES`, `HONOR_SIGNED_ZEROS`, `HONOR_SIGN_DEPENDENT_ROUNDING`

## Control Flow

1. Most callers enter through a high-level API such as `real_arithmetic`, `real_convert`, `real_from_string`, or `real_to_target`.
2. Arithmetic dispatches by tree code. Binary operations use internal helpers like `do_add`, `do_multiply`, and `do_divide`, while decimal operands divert to decimal-specific helpers.
3. Results stay in GCC’s normalized internal format, where the significand is fractional and wider than any target format to preserve correct rounding.
4. `round_for_format` is the central narrowing step: it handles denormals, exponent range checks, sticky/guard-bit rounding, signed-zero policy, and NaN cleanup before target encoding.
5. Parsing flows split by syntax:
  - decimal strings use MPFR-backed conversion plus sticky-bit repair
  - hexadecimal strings are parsed manually into significand/exponent fields
  - special tokens build canonical infinities and NaNs
6. Formatting flows split similarly:
  - decimal formatting computes powers of ten, emits digits, rounds for round-trip fidelity, and optionally rechecks by reparsing in checking builds
  - hexadecimal formatting directly walks significand nibbles
7. Target serialization calls `real_to_target` / `real_from_target`, which route through the selected `real_format`’s `encode` and `decode` function pointers.

## Dependencies

- Core GCC scalar types and mode/type metadata from `rtl.h`, `tree.h`, and `tm.h`.
- MPFR-backed bridge routines through `realmpfr.h` for decimal parsing, constants, and conversions.
- Decimal floating-point codec support from `dfp.h`.
- Global optimization/semantics flags such as `flag_finite_math_only`, `flag_signaling_nans`, `flag_signed_zeros`, and `flag_rounding_math`.

## Integration Points

- Used broadly by constant folding, front-end literal parsing, middle-end simplification, target encoding/decoding, and built-in math constant construction.
- Bridges GCC’s language-independent real-number semantics with target-specific FP layouts via `real_format` tables and codec callbacks.
- Supports both binary and decimal floating-point modes, so it sits at the boundary between generic numeric reasoning and per-format lowering.
- The `HONOR_*` helpers feed optimization legality decisions elsewhere in GCC by exposing whether NaNs, infinities, signed zero, or rounding mode changes are semantically observable.

## Risks

- The file combines many responsibilities: arithmetic, parsing, formatting, target codecs, and semantic policy checks. That breadth makes local changes easy to ripple into unrelated behavior.
- Correctness depends on subtle invariants around extra precision, sticky bits, denormal handling, and exponent bounds; off-by-one mistakes here would silently corrupt constant folding.
- There are many format-specific encode/decode paths with endianness and NaN-policy variations, so uncommon target formats are especially vulnerable to regressions.
- Decimal and binary flows share public APIs but diverge internally; partial fixes in one path can leave semantic mismatches in the other.

## Test/Build Signals

- The file contains compile-time architecture assumptions such as the `HOST_BITS_PER_LONG` check and many `gcc_assert`/`gcc_unreachable` guards.
- `real_to_decimal_for_mode` performs a round-trip assertion in checking builds by reparsing the generated string and verifying `real_identical`.
- Successful compilation requires the MPFR and decimal-FP support layers to match the expected APIs from `realmpfr.h` and `dfp.h`.
- The breadth of exported format descriptors means link/build failures tend to surface quickly if any codec signature or `real_format` layout changes.
