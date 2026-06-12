# Research: sources/gcc/libgcc/config/libbid/bid64_to_bid128.c

## Purpose
This file implements bidirectional conversion between BID decimal64 and BID decimal128. It expands decimal64 values into decimal128 without loss and compresses decimal128 values back to decimal64 with rounding, exactness tracking, and special-value translation.

## Important APIs/data structures
The exported entry points are `bid64_to_bid128` and `bid128_to_bid64`. They use decoded sign/exponent/coefficient fields, `UINT128` wide coefficients, reciprocal-based scaling temporaries such as `Qh`, `Ql`, `T128`, and `TP128`, and the usual rounding tables `round_const_table_128`, `reciprocals10_128`, and `recip_scale`.

## Control flow
`bid64_to_bid128` is the simple direction: it unpacks the decimal64 input, preserves NaN and infinity payload conventions, widens the coefficient into a 128-bit container, rebiases the exponent from decimal64 to decimal128, and packs the result with `get_BID128_very_fast`. `bid128_to_bid64` is more involved. It first handles NaN, infinity, and zero, including special payload compaction for NaNs. For finite values it checks whether the decimal128 coefficient already fits within 16 digits; if not, it estimates extra digits, adjusts the exponent accordingly, chooses a rounding mode with sign-aware inversion for directed modes, and removes excess digits by adding a rounding constant and multiplying by a reciprocal power of ten. It then applies tie corrections, sets exact/inexact and underflow flags as appropriate, rebiases the exponent back to decimal64, and finally calls `get_BID64` to perform the final pack.

## Dependencies
The file depends on `bid_internal.h` for unpacking, packing, 128-bit helpers, decimal bias constants, rounding tables, and status-flag support. It does not use external libraries but shares a large amount of machinery with quantize and cross-size conversion code elsewhere in libbid.

## Integration points
This file is the precision-bridge between decimal64 and decimal128 and is therefore central to mixed-precision arithmetic, runtime helper lowering, and any API surface that exposes both formats. The decimal128-to-decimal64 path must agree with `bid64_quantize`, integer conversions, and formatting code on midpoint and underflow behavior.

## Risks
The narrowing path is the risky half. It combines size reduction, exponent rebiasing, underflow detection, and rounding-mode-dependent tie handling in one routine. NaN payload translation between formats is another subtle area, because the file preserves payload bits while also rescaling or truncating them according to the destination encoding rules.

## Test/build signals
There are no local tests. Valuable regression signals include exact widening/narrowing round trips for representable values, decimal128 inputs with more than 16 digits, underflow into tiny decimal64 values, all rounding modes around midpoint cases, and NaN/infinity payload preservation in both directions.
