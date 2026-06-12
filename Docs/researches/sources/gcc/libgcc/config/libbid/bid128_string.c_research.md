# Research: sources/gcc/libgcc/config/libbid/bid128_string.c

## Purpose
This file implements bidirectional string conversion for decimal128 BID values. `bid128_to_string` formats a BID decimal128 into a signed scientific string, and `bid128_from_string` parses textual decimal input back into a BID decimal128 encoding with rounding and special-value recognition.

## Important APIs/data structures
The public APIs are `bid128_to_string` and `bid128_from_string`. Formatting uses `UINT128` coefficients, temporary 18-digit chunks (`HI_18Dig`, `LO_18Dig`), `MiDi` buffers, and conversion tables from `bid128_2_str.h` / `bid128_2_str_macros.h`. Parsing uses a local character buffer up to `MAX_STRING_DIGITS_128`, tracks digits before/after the radix point, explicit exponent text, sticky bits for discarded digits, and pack-time fields such as `sign_x`, `coeff_high`, and `coeff_low`.

## Control flow
`bid128_to_string` first distinguishes special values, zero, and ordinary finite numbers. For finite nonzero values it extracts sign/exponent/coefficient, treats non-canonical encodings as zero, converts the coefficient into millennial-digit chunks with lookup-table normalization, and emits a signed `E` exponent suffix. `bid128_from_string` trims whitespace, recognizes `Inf`/`Infinity` and `sNaN`/`qNaN` spellings case-insensitively, parses sign, strips leading zeros, collects digits around a single radix point, parses an optional exponent, and then rounds or truncates the decimal coefficient to the 34-digit BID limit using sticky-bit information. It finally packs the coefficient/exponent into a BID value, returning NaN for malformed syntax or impossible forms.

## Dependencies
The file includes `<stdio.h>` plus `bid_internal.h`, `bid128_2_str.h`, and `bid128_2_str_macros.h`. It depends on large precomputed string tables such as `char_table2`, `char_table3`, and `mod10_18_tbl`, along with pack/unpack helpers and runtime rounding/flag state from the core BID library. An external helper `bid128_coeff_2_string` is declared but the visible formatting path mostly uses macro/table-based conversion directly.

## Integration points
This file is the textual boundary for decimal128 values. Any consumer that prints or parses decimal runtime values will flow through it, so its syntax, sign formatting, canonicalization rules, and exponent handling need to align with the arithmetic and classification layers. Parsing also depends on the same rounding-mode conventions used by arithmetic operations, which ties it into the broader runtime environment.

## Risks
String parsing is the riskiest area here because the code manually handles whitespace, signs, radix points, exponent text, leading zeros, sticky bits, and special tokens in a single long function. There is also implicit coupling between formatting decisions and parser acceptance, but the two directions are implemented separately. The code uses `sprintf` for exponent text in formatting, which is small in scope but still a host-library dependency inside otherwise table-driven logic.

## Test/build signals
The inclusion of dedicated string-conversion headers and large table usage marks this as a self-contained conversion subsystem inside libbid. There are no embedded tests. Important coverage would include round-tripping ordinary values, maximal 34-digit coefficients, malformed syntax, multiple radix points, huge exponents, signed zeros, special values, and inputs with more than 34 significant digits that require sticky-bit rounding.
