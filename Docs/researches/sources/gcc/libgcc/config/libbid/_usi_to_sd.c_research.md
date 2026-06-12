# Research: sources/gcc/libgcc/config/libbid/_usi_to_sd.c

## Purpose
This file provides `__bid_floatunssisd`, the runtime conversion helper from `USItype` to `_Decimal32`. It uses the existing BID64 unsigned-integer constructor first, then narrows that representation into BID32.

## Important APIs/Data Structures
- `_Decimal32 __bid_floatunssisd(USItype x)`: exported libgcc helper.
- `union decimal32`: reinterprets the final BID32 bit pattern as `_Decimal32`.
- `UINT64 res64`: temporary storage for the intermediate BID64 encoding.
- `__bid64_from_uint32` and `__bid64_to_bid32`: shared helpers for construction and narrowing.

## Control Flow
The function has a short two-step pipeline: build a BID64 representation from the unsigned input, convert that BID64 value to BID32, then return the decimal view through `union decimal32`. There is no local conditional handling.

## Dependencies
- Includes `bid_conf.h`, `bid_functions.h`, and `bid_gcc_intrinsics.h`.
- Requires the declarations for the two conversion helpers and the union layout for `_Decimal32`.

## Integration Points
This symbol bridges front-end integer conversions to the BID32 runtime. The intermediate BID64 path suggests the implementation reuses existing normalization/rounding logic instead of duplicating a direct uint32-to-BID32 encoder here.

## Risks
- Narrowing from BID64 to BID32 makes correctness depend on `__bid64_to_bid32`, especially for values near `_Decimal32` precision limits.
- There is no local overflow or inexact signaling path; all such behavior is delegated.

## Test/Build Signals
- No local tests, asserts, or feature guards are present.
- Build requires the BID conversion helpers and target decimal support headers.
- Good regression inputs would include values that fit exactly in `_Decimal32` and values that require rounding during the BID64-to-BID32 step.
