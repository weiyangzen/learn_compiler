# Research: sources/gcc/gcc/sreal.cc

## Purpose
Implements GCC’s lightweight scaled-real number type used for approximate numeric reasoning where full IEEE floating-point support is unnecessary.

## Important APIs/Data Structures
- Member functions `dump`, `shift_right`, `to_int`, `to_nearest_int`, `to_double`, arithmetic operators, and streaming helpers implement the runtime behavior of `sreal`.
- `stream_out` and `stream_in` serialize values through GCC’s LTO/data-streamer layer.
- Selftests cover arithmetic, comparison, shifting, division, and conversion quality.

## Control Flow
Arithmetic is built around the normalized representation `sig * 2^exp`. Addition and subtraction align exponents by right-shifting the smaller operand with rounding, then construct a normalized result. Multiplication multiplies significands and combines exponents, with underflow-to-zero and normalization handled centrally. Division scales the numerator by `SREAL_PART_BITS`, divides, and adjusts the exponent downward. Conversion routines clamp on extreme exponents and distinguish truncating vs nearest-integer behavior.

## Dependencies
Depends on `sreal.h` for normalization logic and type layout, `math.h` for `ldexp`/`lround`, and GCC infrastructure such as `backend.h`, `data-streamer.h`, `tree.h`, `gimple.h`, and `cgraph.h`.

## Integration Points
The file provides both computation and persistence: optimization code can manipulate `sreal` values directly, while streaming hooks allow values to survive serialization boundaries. Debug helpers make it easier to inspect these approximate numbers during compiler development.

## Risks
This is intentionally not IEEE real arithmetic: NaN and infinity are unsupported, precision is limited, and the representation saturates on overflow or drops to zero on underflow. Consumers must understand that results are approximate and normalized after each operation, which can hide intermediate precision loss.

## Test/Build Signals
`sreal_cc_tests` is extensive for a utility type: it checks comparisons against integers, algebraic identities, shifting, sign behavior in division, truncation vs rounding, and approximate agreement with `double` over broad sampled ranges.
