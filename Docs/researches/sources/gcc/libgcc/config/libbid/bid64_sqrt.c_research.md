# Research: sources/gcc/libgcc/config/libbid/bid64_sqrt.c

## Purpose
This file implements square-root operations that produce decimal64 results. It contains the native decimal64 square root and also a `bid64q_sqrt` path that accepts a decimal128 operand and rounds the result down into decimal64.

## Important APIs/data structures
The entry points are `bid64_sqrt` and `bid64q_sqrt`. The file uses `UINT128` and `UINT256` temporaries, floating-point approximations via `double`, bit-length and digit-estimation helpers, the `short_sqrt128` helper from `bid_sqrt_macros.h`, and environment-state macros such as `DFP_INIT_ROUNDMODE` and `DFP_RESTORE_ROUNDMODE`. It also conditionally uses `<fenv.h>` to preserve host binary exception flags when `UNCHANGED_BINARY_STATUS_FLAGS` is enabled.

## Control flow
`bid64_sqrt` begins by forcing round-to-nearest in the host environment, then handles NaNs, infinities, zeros, and negative finite inputs. For positive finite values it estimates coefficient digits, adjusts odd exponents by multiplying the coefficient by 10, checks for a quick exact square via `sqrt((double)A10)`, and otherwise scales the operand into a 31-digit range. It converts that scaled integer to `double`, computes an approximate square root, refines the integer result by comparing squared candidates against the scaled operand, and then applies midpoint-sensitive rounding depending on the active decimal rounding mode before repacking. `bid64q_sqrt` repeats the same idea for decimal128 input but with much larger temporaries: it handles decimal128 specials, detects exact square roots via `short_sqrt128` and exact squaring checks, rescales the 128-bit coefficient, compares midpoint squares in 256-bit space, and finally packs a decimal64 result while setting underflow and inexact when the final exponent must be clamped.

## Dependencies
This file depends on `bid_internal.h`, `bid_sqrt_macros.h`, and optionally `<fenv.h>`. It uses wide integer multiply/shift helpers, decimal power tables, reciprocal tables, and packing functions from the core libbid runtime, plus the system `sqrt` function for initial approximation.

## Integration points
The square-root routines sit at the boundary between decimal arithmetic and host binary floating-point support. They must preserve libbid’s decimal exception semantics while temporarily using binary `sqrt` for approximation, and `bid64q_sqrt` also bridges decimal128 input into decimal64 output, making it relevant to mixed-precision conversions.

## Risks
This is one of the most complex files in the subset. Risks include accidental dependence on host floating-point environment state, midpoint misclassification in the refine-and-round stage, and divergence between the decimal64 and decimal128-input paths. The exact/inexact distinction is also subtle because the file mixes approximate binary square roots with integer proofs and post-correction.

## Test/build signals
The file has no embedded tests. High-value signals include exact perfect-square inputs, odd-exponent operands that require scaling by 10, negative finite inputs and `-Inf` invalid handling, round-mode-sensitive midpoint cases, and decimal128 inputs whose exact square root does or does not fit naturally into decimal64 precision.
