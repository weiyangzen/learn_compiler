# Research: sources/gcc/libgcc/config/libbid/bid128_sqrt.c

## Purpose
This file implements square root for BID decimal values: `bid128_sqrt` for decimal128 input/output and `bid128d_sqrt` for decimal64 input widened into a decimal128-style work path. It computes correctly rounded decimal square roots while preserving IEEE exception behavior.

## Important APIs/data structures
The exported APIs are `bid128_sqrt` and `bid128d_sqrt`. Internally the algorithm uses unpacked coefficients (`CX`, `A10`, `CS`), wide temporaries `UINT256` (`C256`, `M256`, `C4`, `C8`) for exact comparison against midpoint regions, and auxiliary tables such as `power10_table_128`, `estimate_decimal_digits`, and `power10_index_binexp_128`. It also relies on helper routines `short_sqrt128` and `long_sqrt128` from `bid_sqrt_macros.h`.

## Control flow
The function begins by forcing a known rounding mode with `DFP_INIT_ROUNDMODE`, then unpacks and resolves NaN, infinity, zero, and negative-input cases. For positive finite values it estimates the coefficient’s decimal digit count from a binary-length approximation, adjusts odd exponents by multiplying the coefficient by 10, and attempts a fast exact-square check using `short_sqrt128`. If that fails, it scales the coefficient to a large integer domain, computes an integer square root with `long_sqrt128`, and then compares `4*C` and midpoint-derived squares to decide final rounding. For non-nearest modes it executes a separate correction path that compares `CS^2` against the scaled operand and adjusts up or down. The final result is packed with exponent halving and inexact signaling when appropriate.

## Dependencies
The file depends on `bid_internal.h`, `bid_sqrt_macros.h`, and optionally `<fenv.h>` when `UNCHANGED_BINARY_STATUS_FLAGS` is enabled. It uses unpack/pack helpers, wide arithmetic intrinsics, exception flags, decimal environment save/restore macros, and binary exception flag save/restore to avoid perturbing host floating-point state while using approximate float-based digit estimation.

## Integration points
This implementation is a specialized arithmetic core rather than a thin wrapper, but it still integrates with libbid’s shared pack/unpack routines and runtime exception model. The decimal64 entry point reuses the same logic after a different unpack stage, so correctness changes here affect both widths. Because it manipulates both decimal and host binary floating-point environment state, it also sits at an integration boundary with the platform math environment.

## Risks
The midpoint and non-nearest rounding logic is intricate and table-driven, making it easy to introduce off-by-one errors in exactness or final rounding direction. The algorithm also depends on float-based digit estimation and external sqrt macros, so debugging requires understanding cross-file invariants. Environment restoration is another risk: failure to restore decimal or binary exception state would have process-wide side effects.

## Test/build signals
The inclusion of `bid_sqrt_macros.h` and optional `fenv.h` is the main build signal that this file has special runtime requirements beyond ordinary BID helpers. There are no local tests. Strong regression coverage would include exact squares, odd vs. even exponents, negative finite inputs, infinities and NaNs, non-nearest rounding modes, and confirmation that host binary exception flags are preserved when the compatibility macro is enabled.
