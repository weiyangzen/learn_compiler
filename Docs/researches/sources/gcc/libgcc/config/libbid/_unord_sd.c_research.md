# Research: sources/gcc/libgcc/config/libbid/_unord_sd.c

## Purpose
This file provides the libgcc entry point `__bid_unordsd2`, which implements an unordered comparison for `_Decimal32` operands. Its job is to adapt GCC's `_Decimal32` ABI to the BID helper layer by converting each operand into the BID-encoded form expected by the comparison routines.

## Important APIs/Data Structures
- `CMPtype __bid_unordsd2(_Decimal32 x, _Decimal32 y)`: exported comparison helper.
- `union decimal32`: used to reinterpret `_Decimal32` as its integer payload.
- `UINT64`: temporary carrier for the widened BID64 representation.
- `__bid32_to_bid64` and `__bid64_quiet_unordered`: external helpers that perform format conversion and NaN-aware unordered comparison.

## Control Flow
The routine is linear. It stores `x` and `y` into `union decimal32` temporaries, converts each 32-bit decimal payload into a BID64-compatible encoding, calls `__bid64_quiet_unordered`, and returns that comparison result without any local branching.

## Dependencies
- Includes `bid_conf.h`, `bid_functions.h`, and `bid_gcc_intrinsics.h`.
- Requires the declarations and layout contracts for `union decimal32`, `CMPtype`, and the BID conversion/comparison helpers.

## Integration Points
This symbol is part of libgcc's compiler-rt style ABI surface for decimal comparisons. Front ends or lowered code that need `_Decimal32` unordered semantics can bind to this wrapper while the heavy comparison logic remains centralized in the BID64 implementation.

## Risks
- Correctness depends on `union decimal32` matching the target ABI representation.
- The widening step means any bug in `__bid32_to_bid64` propagates directly into comparison results.
- The file contains no local NaN or signaling-special-case logic; all edge-case handling is delegated.

## Test/Build Signals
- No standalone tests or assertions are present here.
- Successful build depends on the BID headers and helper symbols being available in the same libgcc configuration.
- The tiny wrapper shape suggests coverage should come from decimal ABI or libgcc runtime tests rather than file-local unit tests.
