# Research: sources/gcc/libgcc/config/libbid/bid128_scalb.c

## Purpose
This file implements `bid128_scalb`, which adds an integer scale factor to the decimal exponent of a BID decimal128 value. It is the decimal analog of exponent scaling: shift the quantum by `n`, normalize where possible, and fall back to the generic packer when rounding is needed.

## Important APIs/data structures
The file exports one API, `bid128_scalb`. It uses unpacked sign/exponent/coefficient state from `unpack_BID128_value`, temporary scaled coefficients `CX2` and `CX8`, and a signed 64-bit accumulator `exp64` to avoid overflow while adjusting the exponent. Constants `DECIMAL_EXPONENT_BIAS_128` and `MAX_DECIMAL_EXPONENT_128` define the supported exponent range.

## Control flow
The function first unpacks the operand. If the value is NaN, infinity, or zero, it mostly returns the canonicalized unpacked payload directly, except that zero gets its exponent clamped into range and repacked so the scaled zero keeps a valid exponent. For ordinary finite inputs it adds `n` to the exponent. If the new exponent is already within range, it repacks directly. If the requested exponent is too large, it tries to normalize by multiplying the coefficient by 10 in place (`CX8 + CX2`) while decrementing the exponent, stopping once either the coefficient reaches the normalization threshold or the exponent re-enters range. If the exponent remains out of range on the low side, it passes an out-of-range exponent into `get_BID128`, which performs the final rounded packing and exception signaling.

## Dependencies
The file includes `bid_internal.h` and depends on `unpack_BID128_value`, `get_BID128_very_fast`, and `get_BID128`. It also uses rounding-mode state and status-flag helpers from the core runtime. The normalization loop uses only simple shifts and 128-bit addition, not general multiplication tables.

## Integration points
`bid128_scalb` sits close to `quantize` and the packing helpers because it mainly manipulates exponent/coefficient representation rather than performing full arithmetic. Any change to `get_BID128`’s overflow/underflow rounding rules will directly affect this function’s low-exponent path. The zero and special-value behavior also needs to stay consistent with classification and string conversion.

## Risks
The function is short but tricky because it mixes three behaviors: special-value passthrough, exponent-only adjustment, and coefficient normalization to avoid overflow. The normalization loop assumes multiplying by 10 can recover representability when the coefficient has spare digits; if those thresholds drift from the packer’s expectations, the function could over-normalize or miss a valid exact result. Passing `0x7fffffff` as a sentinel overflow exponent also couples this file tightly to packer internals.

## Test/build signals
The file’s minimal include surface and single entry point indicate a compact runtime helper rather than a standalone subsystem. There are no inline tests. High-value test cases would include scaling zeros, large positive scales that can and cannot be absorbed by coefficient normalization, negative scales that force rounded repacking, and NaN/infinity passthrough with signaling-NaN invalid flag behavior.
