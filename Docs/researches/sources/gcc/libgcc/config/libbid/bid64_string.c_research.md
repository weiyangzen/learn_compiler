# Research: sources/gcc/libgcc/config/libbid/bid64_string.c

## Purpose
This file implements decimal64 string formatting and parsing. It provides the textual boundary of the decimal64 runtime by converting BID-encoded values to scientific-notation strings and reconstructing BID values from character input.

## Important APIs/data structures
The exported APIs are `bid64_to_string` and `bid64_from_string`. Important data structures include MiDi conversion buffers for formatting, digit tables and conversion macros from `bid128_2_str.h` and `bid128_2_str_macros.h`, decoded sign/exponent/coefficient fields, and parser state such as `ndigits`, `add_expon`, `dec_expon_scale`, `right_radix_leading_zeros`, `midpoint`, `rounded`, and `rounded_up`.

## Control flow
`bid64_to_string` first unpacks the operand and handles NaN, infinity, and zero specially, emitting strings like `+Inf`, `-QNaN`, or a signed zero with explicit `E` exponent. For ordinary finite values it converts the coefficient into decimal characters by decomposing it into MiDi chunks, emitting the significand without leading zeros, and then appending an explicit signed exponent adjusted by the decimal64 bias. `bid64_from_string` does the reverse: it trims leading whitespace, recognizes case-insensitive `inf`, `infinity`, `snan`, and generic NaN spellings, parses the optional sign, tracks a single radix point, skips leading zeros carefully so exponent biasing is preserved, accumulates up to 16 significant digits, and rounds additional digits according to the active rounding mode. If an exponent suffix is present it parses that as well, combines it with the digit-shift adjustments, and then calls `get_BID64` or `get_BID64_UF` to pack the final result with overflow or underflow handling.

## Dependencies
The file depends on `<ctype.h>`, `bid_internal.h`, `bid128_2_str.h`, and `bid128_2_str_macros.h`. It uses the shared digit-estimation tables and pack helpers from `bid_internal.h`, and it reuses the MiDi chunk-conversion infrastructure originally built for larger decimal formats.

## Integration points
These routines are the interface between textual decimal I/O and libbid’s internal BID encoding. They are relevant to debugging, language runtime formatting/parsing, tests, and any ABI layer that needs a stable string form. Because the parser ultimately delegates packing to `get_BID64`, it shares rounding and underflow semantics with arithmetic results.

## Risks
Parsing and formatting are both edge-case heavy. Risks include incorrect handling of multiple radix points, exponent syntax, or leading-zero exponent adjustments, and subtle rounding mistakes once more than 16 digits are seen. The formatting side depends on reused MiDi macros, so any mismatch between coefficient canonicalization and emitted digits can create surprising non-round-trippable strings.

## Test/build signals
The file has no local tests. Important regression signals include round trips for ordinary finite values, formatting and parsing of zeros with different exponents, case-insensitive parsing of `Inf`/`NaN` spellings, inputs longer than 16 digits that trigger rounding, malformed strings that should return NaN, and underflow/overflow cases that route through `get_BID64_UF` or `get_BID64`.
