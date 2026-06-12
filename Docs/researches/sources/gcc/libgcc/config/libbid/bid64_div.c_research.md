# Research: sources/gcc/libgcc/config/libbid/bid64_div.c

## Purpose
This file implements BID64 division and a mixed-width BID64-by-BID128 division helper. The main `bid64_div` routine performs decimal quotient formation, exactness trimming, rounding, exception signaling, and result packing for BID64 operands.

## Important APIs/Data Structures
- `bid64_div(UINT64 x, UINT64 y, ...)`: primary BID64 division entry point.
- `bid64dq_div(UINT64 x, BID128 y, ...)`: mixed-width helper generated through `TYPE0_FUNCTION_ARGTYPE1_ARG128`.
- `unpack_BID64` and `unpack_BID128_value`: decode operands and classify specials.
- `UINT128 CA`, `CT`, `CQ`, `CR`, `Qh`, `Tmp`; `UINT256 CA4`, `P256`, `QB256`: multiword temporaries for scaled dividend fragments, quotient accumulation, and reciprocal rounding.
- External tables: `convert_table`, `factors`, `packed_10000_zeros`, plus shared `power10_table_128`, `power10_index_binexp`, `reciprocals10_128`, and `recip_scale`.
- Build-time rounding helpers from `bid_div_macros.h`, including `DFP_INIT_ROUNDMODE` and `DFP_RESTORE_ROUNDMODE`.

## Control Flow
`bid64_div` begins by forcing the host binary rounding mode to round-to-nearest for the duration of its internal double/float estimates. It unpacks both operands, handles NaNs, infinities, zeros, divide-by-zero, and the `Inf/Inf` and `0/0` invalid cases, then computes a provisional decimal exponent difference.

For finite division, the algorithm splits based on `coefficient_x < coefficient_y`. If the dividend coefficient is smaller, it scales the dividend by a power of ten chosen from a binary exponent estimate so quotient generation starts near 16 digits. If the dividend is larger, it forms an initial integer quotient using double-assisted division, checks the exact-division case, and scales the remainder so the final coefficient reaches the BID64 precision window.

After setup, the code refines the quotient using either native 64-bit division or iterative multiword division, depending on whether the scaled remainder fits in 64 bits. It then checks exactness. Exact results may have trailing zeros removed using factor tables or decimal chunk decomposition so the exponent can be increased while preserving value. Inexact results take one of several rounding branches keyed by IEEE rounding-mode macros or runtime `rnd_mode`, with explicit remainder comparisons against the divisor. Underflow paths use `get_BID64_UF`; normal/overflow-aware packing uses `fast_get_BID64_check_OF`.

`bid64dq_div` mirrors the same structure for a BID64 dividend and BID128 divisor, but upgrades scaling, quotient formation, and exactness trimming to 128/256-bit helpers such as `__div_128_by_128` and `__div_256_by_128`.

## Dependencies
- `bid_internal.h` for core BID support and multiword arithmetic primitives.
- `bid_div_macros.h` for temporary rounding-mode changes and shared division support macros.
- `<fenv.h>` when `UNCHANGED_BINARY_STATUS_FLAGS` is enabled so binary exception flags can be preserved.
- Shared libbid tables for powers of ten, reciprocal approximations, decimal digit estimates, and trailing-zero compression.

## Integration Points
This file is the decimal division backend for BID64 and partially for mixed-width division. It feeds any higher-level decimal operator or runtime library routine that needs quotient formation with IEEE 754 status behavior. Its exactness trimming also affects textual conversions or downstream computations that depend on canonicalized trailing-zero removal.

## Risks
- The implementation mixes host binary floating-point estimates with exact integer refinement, so preserving and restoring the host rounding/exception state is critical.
- There are several deeply nested branches for exactness, underflow, and quotient scaling; boundary errors near 16 digits or near exponent limits are plausible failure points.
- The mixed-width helper reuses the same ideas with larger integer widths, which increases maintenance cost and the chance of divergence from the main BID64 path.

## Test/Build Signals
- The inclusion of `bid_div_macros.h` and optional `<fenv.h>` indicates special build sensitivity around floating-point environment handling.
- Useful tests should cover exact quotients with removable trailing zeros, inexact half-way cases under every rounding mode, `x/0`, `0/0`, `Inf/Inf`, and quotients near overflow and underflow thresholds.
- The mixed-width `bid64dq_div` path also needs dedicated coverage because it uses separate 128/256-bit quotient refinement logic.
