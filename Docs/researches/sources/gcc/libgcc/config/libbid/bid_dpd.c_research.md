# Research: sources/gcc/libgcc/config/libbid/bid_dpd.c

## Purpose
`bid_dpd.c` implements encoding conversion and canonicalization between BID (binary integer decimal encoding) and DPD (densely packed decimal encoding) for 32-, 64-, and 128-bit decimal formats. It also includes helpers that canonicalize an already-BID-encoded value without changing its numeric meaning.

## Important APIs/Data Structures
- BID canonicalization/repacking:
  - `bid_to_bid32`
  - `bid_to_bid64`
  - `bid_to_bid128`
  - `bid32_canonize`
  - `bid64_canonize`
  - `bid128_canonize`
- BID <-> DPD conversion:
  - `bid_to_dpd32`, `bid_to_dpd64`, `bid_to_dpd128`
  - `dpd_to_bid32`, `dpd_to_bid64`, `dpd_to_bid128`
- Parsed field model used throughout:
  - sign bit
  - combination field (`comb`)
  - exponent (`exp`)
  - trailing/significand payload
- Lookup tables from `bid_b2d.h`:
  - `b2d`, `b2d2`, `b2d3`, `b2d4`, `b2d5`
  - `d2b`, `d2b2`, `d2b3`, `d2b4`, `d2b5`
- Constructors and packers:
  - `very_fast_get_BID32`
  - `very_fast_get_BID64`
  - `get_BID32`
  - `get_BID128_fast`

## Control Flow
The 32-, 64-, and 128-bit routines all follow the same high-level flow:
1. Decode the combination field to determine whether the operand is a normal number, infinity, or NaN.
2. For normal values, reconstruct the unbiased significand and exponent.
3. Detect non-canonical significands and zero or canonicalize them as required by the format.
4. Translate between BID coefficient layout and DPD-packed digit groups.
5. Repack the result with the appropriate constructor and restore special-case payload/sign bits.

Notable details:
- `bid_to_dpd32` and `bid_to_dpd64` split coefficients into decimal groups (`b0`, `b1`, etc.) and map each group through `b2d*` tables.
- `dpd_to_bid32` and `dpd_to_bid64` reverse that process with `d2b*` tables.
- `bid_to_dpd128` handles a 34-digit coefficient by repeatedly multiplying by a constant equivalent to `2^128 / 1000 + 1` and extracting 3-digit groups.
- `bid_to_bid128` and `bid128_canonize` explicitly sanitize non-canonical NaN payloads and non-canonical coefficients before rebuilding the 128-bit BID encoding.

## Dependencies
- Includes `bid_internal.h` and `bid_b2d.h`.
- Uses word-order helpers such as `HIGH_128W`, `LOW_128W`, and `BID_SWAP128`.
- Depends on external constructor helpers declared elsewhere in the library.

## Integration Points
- `bid_conf.h` exports all conversion and canonicalization symbols under `__bid_*` names.
- These functions are the bridge between different IEEE 754 decimal interchange encodings, so they sit at an API boundary rather than just serving internal math.
- The table-driven decimal packing here complements the constant tables in `bid_convert_data.c`, although the latter is not directly included in this file.

## Risks
- The code is bit-layout sensitive. Any mistake in the combination-field decode rules changes numeric interpretation.
- Canonicalization rules for NaNs and oversized significands are hand-coded per width; divergence between widths is a maintenance risk.
- The code uses direct memory reinterpretation patterns like `*(UINT32 *)&da` / `*(UINT64 *)&da` and raw word access for 128-bit values, so portability depends on the surrounding build assumptions.
- Big-endian handling is explicitly managed for decimal128; regressions there would only appear on less common targets.

## Test/Build Signals
- Round-trip tests are essential:
  - BID -> DPD -> BID for 32/64/128
  - DPD -> BID -> DPD for the same widths
- Special-value coverage should include infinities, quiet/signaling NaNs, and non-canonical payloads/significands.
- Boundary tests should cover coefficients at and just above `10^7`, `10^16`, and `10^34`.
- Big-endian and little-endian builds should both be exercised because the 128-bit paths depend on word-order macros and `BID_SWAP128`.
