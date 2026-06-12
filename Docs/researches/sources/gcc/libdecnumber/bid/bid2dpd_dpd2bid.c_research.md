# Research: sources/gcc/libdecnumber/bid/bid2dpd_dpd2bid.c

## Purpose
This file implements the actual bit-level conversion routines between BID and DPD encodings for decimal32, decimal64, and decimal128 values. It is the computational core behind the higher-level decimal wrapper functions.

## Important APIs/Data Structures
The externally visible functions are `_bid_to_dpd32`, `_dpd_to_bid32`, `_bid_to_dpd64`, `_dpd_to_bid64`, `_bid_to_dpd128`, and `_dpd_to_bid128`. Key helper data structures are `UINT128`, `dm103`, and the many lookup tables pulled from `bid2dpd_dpd2bid.h`. Important internal macros are `__mul_64x64_to_128`, `__add_128_64`, `__add_128_128`, and `__mul_128x128_high`, which provide fixed-width arithmetic used by the 64-bit and 128-bit conversion paths.

## Control Flow
Each width follows the same broad pattern: extract sign, combination-field bits, exponent, and coefficient; detect special encodings for NaN and infinity; normalize or reject noncanonical coefficients; convert coefficient chunks through table lookups; then rebuild the target encoding. The 32-bit path uses direct division into three decimal groups, the 64-bit path uses reciprocal-multiply decomposition around powers of `10^3` and `10^9`, and the 128-bit path uses wider reciprocal arithmetic plus multiple chunk-extraction stages before assembling the target words.

## Dependencies
The file depends directly on `bid-dpd.h` for storage types and public declarations, and on `bid2dpd_dpd2bid.h` for reciprocal constants and dense DPD/BID mapping tables. It also depends on host-visible `_Decimal*` storage conventions because its callers feed values through host/IEEE byte-order bridge functions.

## Integration Points
`decimal32.c`, `decimal64.c`, and `decimal128.c` call these routines after converting between host-endian decimal types and the expected in-memory layout. `Makefile.in` compiles this file separately as `bid2dpd_dpd2bid.o`, making it the shared translation layer for all BID wrapper precisions.

## Risks
This file is highly representation-sensitive. Small mistakes in combination-field masks, reciprocal constants, or word-order assumptions would silently corrupt numeric encodings. The 128-bit path is especially fragile because it mixes custom 128-bit arithmetic macros, noncanonical-significand checks, and split-word reconstruction. Special values are mostly passed through unchanged, so any mismatch with external NaN payload or infinity conventions would propagate directly.

## Test/Build Signals
`Makefile.in` has an explicit compile rule for this file and its large table header, so syntax and declaration regressions are build-visible. There are no local assertions or self-tests in the file; confidence must come from conversion round-trip tests elsewhere or from downstream decimal API tests exercising BID/DPD interchange.
