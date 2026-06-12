# Research: sources/gcc/libgcc/config/libbid/bid64_scalb.c

## Purpose
This file implements `bid64_scalb`, the decimal64 scaling-by-exponent operation. It adjusts the stored exponent by an integer amount, normalizes the coefficient when possible, and falls back to general packing logic when underflow or overflow handling requires rounding.

## Important APIs/data structures
The only public API is `bid64_scalb`. Important state consists of decoded sign, exponent, and coefficient fields, a signed 64-bit accumulator `exp64` used to add the scale amount safely, and the rounding-mode dependent `get_BID64` fallback path. The file relies on constants `MAX_DECIMAL_EXPONENT`, `DECIMAL_EXPONENT_BIAS`, and the standard special-value masks from `bid_internal.h`.

## Control flow
The function unpacks the operand and first handles specials. NaNs are quieted and signaling NaNs raise invalid; infinities and zeros mostly preserve payload/sign while clamping the stored exponent field for zero. For ordinary finite numbers it computes `exp64 = exponent_x + n`. If the result stays inside the decimal64 exponent range, it repacks immediately. If the target exponent is too large, it repeatedly multiplies the coefficient by 10 while decrementing the exponent until either the value becomes representable or the coefficient can no longer absorb scale. If overflow still remains, it marks the exponent as overflowed and delegates to `get_BID64`. When the exponent falls below zero, it also delegates to `get_BID64`, which performs the required rounding and status handling for subnormal or underflowed results.

## Dependencies
The file depends on `bid_internal.h` for unpacking, quiet-NaN handling, packing helpers, and rounding/status machinery. It does not use any external library code.

## Integration points
`bid64_scalb` is the decimal analog of scaling by a radix exponent and is likely used by higher-level libbid APIs and compiler-generated runtime helpers that implement decimal exponent adjustment. Its use of `get_BID64` means it shares underflow/overflow semantics with the library’s generic packing layer.

## Risks
The normalization loop is simple but sensitive: multiplying the coefficient by 10 until the exponent re-enters range assumes the coefficient has headroom and that repeated scaling will not violate canonical limits unexpectedly. Another risk is special zero handling, where the file preserves zero while clamping the exponent independently from ordinary finite normalization.

## Test/build signals
There are no local tests. Good regression cases include exponent adjustments that remain in range, overflow that is rescued by coefficient normalization, overflow that still requires `get_BID64`, underflow into subnormal/zero, and NaN/zero behavior when the scale amount is very large positive or negative.
