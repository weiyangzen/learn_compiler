# Research: sources/gcc/gcc/dfp.h

## Purpose
`dfp.h` declares GCC's decimal floating-point support API. It is a narrow interface layer exposing encoding/decoding, arithmetic, rounding, conversion, formatting, and integer-extraction routines for `REAL_VALUE_TYPE`.

## Important APIs/data structures
- Encoding/decoding entry points:
  - `encode_decimal32`, `encode_decimal64`, `encode_decimal128`
  - `decode_decimal32`, `decode_decimal64`, `decode_decimal128`
- Arithmetic/conversion entry points:
  - `decimal_do_compare`
  - `decimal_real_from_string`
  - `decimal_round_for_format`
  - `decimal_real_convert`
  - `decimal_real_to_decimal`
  - `decimal_do_fix_trunc`
  - `decimal_real_maxval`
  - `decimal_real_to_integer` overloads
- Conditional tree-facing API:
  - `decimal_real_arithmetic` is only declared when `TREE_CODE` is available, which keeps tree-dependent surface area out of lower-level inclusions.
- The signature set centers on `REAL_VALUE_TYPE`, `real_format`, `machine_mode`, `wide_int`, and optional `tree_code`.

## Control flow
- The header itself does not implement logic, but its API shape implies a typical flow:
  - create/parse decimal values with `decimal_real_from_string`,
  - perform arithmetic or format-specific rounding,
  - encode/decode machine representations,
  - convert to binary/internal integer forms when generic middle-end logic needs them.
- The grouped declarations also separate representation concerns from arithmetic concerns, reflecting the implementation split in `dfp.cc`.

## Dependencies
- The header assumes prior availability of core GCC numeric types such as `REAL_VALUE_TYPE`, `real_format`, `machine_mode`, `wide_int`, and `HOST_WIDE_INT`.
- The `TREE_CODE` guard shows that some consumers include this header from tree-aware layers while others use it from lower-level numeric code.

## Integration points
- `dfp.h` is the public contract consumed by any GCC code that needs decimal IEEE encoding or decimal-aware `REAL_VALUE_TYPE` operations.
- It hides the `decNumber` implementation choice from callers; users depend only on GCC numeric types and these function entry points.

## Risks
- The API is intentionally low-level and pointer-based, so callers must supply correctly initialized formats, buffers, and result storage.
- Because the interface overloads several conversion directions, misuse is easy if callers do not track whether a `REAL_VALUE_TYPE` is already decimal.
- Conditional exposure of `decimal_real_arithmetic` means inclusion order and preprocessing environment matter.

## Test/build signals
- This header offers no direct tests; build signal is successful linkage against `dfp.cc` and correct use by the compiler's real-number subsystem.
- The small, focused API suggests the primary validation surface is integration behavior rather than standalone unit testing.
