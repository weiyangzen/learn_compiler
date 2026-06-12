# Research: sources/gcc/libgcc/config/libbid/bid128_minmax.c

## Purpose
This file implements the decimal128 min/max family for BID-encoded values: `bid128_minnum`, `bid128_minnum_mag`, `bid128_maxnum`, and `bid128_maxnum_mag`. It is responsible for IEEE-style selection semantics across finite values, zeros, infinities, signaling/quiet NaNs, and non-canonical encodings that libbid treats as zero.

## Important APIs/data structures
The public surface is the four selection routines above, each exposed in call-by-reference and return-by-value forms through `DECIMAL_CALL_BY_REFERENCE`. Core data structures are `UINT128` for BID decimal128 payloads, plus temporary `UINT192` and `UINT256` buffers used to scale significands when exponents differ. The code relies on `MASK_*` bit masks from `bid_internal.h` to decode sign, exponent, coefficient, NaN, infinity, and steering-bit layouts.

## Control flow
Each routine follows the same broad shape. It byte-swaps inputs with `BID_SWAP128`, canonicalizes special and non-canonical inputs, then runs an ordered case analysis: NaNs first, then bitwise equality, infinities, zero handling, sign handling, equal-exponent comparison, simple dominance checks, and finally compensated comparison when exponents differ by less than 34 decimal digits. The compensated path multiplies one significand by a power-of-ten table entry (`ten2k64` or `ten2k128`) into 192- or 256-bit temporaries, then compares adjusted coefficients to decide which operand to return. The magnitude variants ignore sign for the value comparison but still preserve the original operand encoding chosen as the result.

## Dependencies
The file depends entirely on `bid_internal.h` machinery: `BID_SWAP128`, `BID_RETURN`, exception flag plumbing via `_EXC_FLAGS_PARAM`, arithmetic helpers like `__mul_64x128_to_192` and `__mul_128x128_to_256`, and lookup tables `ten2k64`/`ten2k128`. It does not allocate memory or call into higher-level runtime services. NaN quieting and invalid-flag setting are implemented locally with mask operations and `*pfpsf |= INVALID_EXCEPTION`.

## Integration points
These functions are leaf-level comparison/selection primitives used by higher decimal floating-point operations that need IEEE 754 minimum/maximum behavior on BID decimal128 values. Their canonicalization rules need to stay aligned with the rest of libbid, especially the comparison and classification code in sibling files, because they reinterpret malformed encodings and NaN payloads the same way those other helpers do.

## Risks
The main risk is semantic drift across four near-duplicate implementations: a fix applied to `minnum` can easily be missed in `maxnum` or the magnitude forms. Another risk is the large amount of hand-coded canonicalization and exponent-compensation logic; small mistakes around steering bits, payload truncation, or the 33-digit threshold would silently change ordering results. The functions also preserve one original operand encoding rather than rebuilding normalized outputs, so callers depend on these exact tie-breaking rules.

## Test/build signals
The file is guarded by `#define BID_128RES` and includes only `bid_internal.h`, which signals it is compiled as part of libbid’s decimal128 runtime rather than as a standalone unit. There are no file-local tests or assertions. Useful validation targets would include NaN precedence, signaling-NaN flagging, non-canonical operands treated as zero, exponent-different but numerically equal encodings, and cross-checks that `minnum`/`maxnum` stay complementary to the library’s quiet comparison routines.
