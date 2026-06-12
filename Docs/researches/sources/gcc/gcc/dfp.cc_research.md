# Research: sources/gcc/gcc/dfp.cc

## Purpose
`dfp.cc` implements GCC's decimal floating-point support for `REAL_VALUE_TYPE`. It converts between GCC's internal real representation and IEEE 754 decimal32/64/128 encodings, delegates arithmetic/comparison to `decNumber`, and handles decimal-to-binary and decimal-to-integer conversions.

## Important APIs/data structures
- Internal helpers:
  - `decimal_from_decnumber`: builds a `REAL_VALUE_TYPE` from a `decNumber`, preserving class/sign/decimal flags.
  - `decimal_to_decnumber`: converts a `REAL_VALUE_TYPE` into `decNumber`, including special handling for a few binary constants (`dconst1`, `dconst2`, `dconstm1`, `dconsthalf`).
  - `decimal_to_binary`, `decimal_from_binary`: bridge decimal and binary internal forms through string conversion.
- Encoding/decoding API:
  - `encode_decimal32`, `decode_decimal32`
  - `encode_decimal64`, `decode_decimal64`
  - `encode_decimal128`, `decode_decimal128`
- Numeric operations:
  - `decimal_do_compare`
  - `decimal_round_for_format`
  - `decimal_real_convert`
  - `decimal_real_to_decimal`
  - `decimal_do_fix_trunc`
  - `decimal_real_to_integer` overloads
  - `decimal_real_arithmetic`
  - `decimal_real_maxval`
- Key external data structures are `REAL_VALUE_TYPE`, `decNumber`, `decContext`, and the packed IEEE decimal types `decimal32`, `decimal64`, and `decimal128`.

## Control flow
- Parsing or binary-decimal conversion typically normalizes through `decNumber` or string form, then `decimal_from_decnumber` stores a decimal128 image into `REAL_VALUE_TYPE::sig`.
- Encode/decode routines convert between `REAL_VALUE_TYPE` and packed IEEE bytes, with explicit word-order handling based on `WORDS_BIGENDIAN` and `FLOAT_WORDS_BIG_ENDIAN`.
- Comparison and arithmetic first coerce non-decimal operands into temporary decimal values, then invoke the appropriate `decNumber` operation and convert the result back.
- `decimal_round_for_format` down-rounds the internal decimal128 representation to decimal32/64 if needed by encoding and decoding through the narrower format.
- Integer conversion truncates toward zero using `decNumberToIntegralValue`, then routes through existing real-to-integer helpers; the wide-int overload has extra logic to scale large positive exponents without overflowing `libdecNumber`.
- `decimal_real_arithmetic` is a dispatch function keyed by `tree_code`, covering add/sub/mul/div, min/max, unary sign ops, and truncation.

## Dependencies
- Includes `dfp.h` for the exported contract.
- Relies on GCC core type headers for `REAL_VALUE_TYPE`, `real_format`, `machine_mode`, and `tree_code`.
- Depends heavily on IBM `decNumber` interfaces via `decimal128.h`, `decimal64.h`, and `decimal32.h`.
- Assumes target/endian macros are defined by the GCC configuration headers.

## Integration points
- The functions declared here are the implementation behind the decimal-float API exported in `dfp.h`.
- The file is clearly intended to be called from generic real-number handling code: comments reference helpers for `real.cc`, and several functions are shaped as adapters around generic `REAL_VALUE_TYPE` workflows.
- `decimal_real_arithmetic` is gated in the header by `TREE_CODE`, so tree-level folding/evaluation can call it when decimal operations are involved.

## Risks
- Many conversions go through strings for binary/decimal bridging and integer conversion. That is simple and consistent, but it is relatively expensive and sensitive to formatting assumptions.
- `decimal_to_decnumber` only allows a small hard-coded set of non-decimal constants as exceptions; other accidental binary inputs hit `gcc_unreachable()`.
- Byte-order logic for decimal64/128 packing is easy to break on unusual host/target combinations.
- Precision/inexactness is reported via `decContext.status`; callers must interpret the boolean return values correctly.
- The wide-int conversion contains custom overflow-avoidance logic for large exponents, which is a subtle correctness hotspot.

## Test/build signals
- The file uses many `gcc_unreachable()` checks, indicating invalid format/mode/code combinations are treated as internal errors.
- It contains no local tests or self-checks; validation signals are successful decimal constant folding, real conversion, and arithmetic behavior in the broader compiler.
- The comments explicitly document format assumptions such as decimal128-sized storage and minimum buffer space for decimal string formatting.
