# Research: sources/gcc/libgcc/config/libbid/_usi_to_dd.c

## Purpose
This file implements `__bid_floatunssidd`, the libgcc conversion helper from `USItype` unsigned integers to `_Decimal64`. It is a thin ABI wrapper around the shared BID64 integer-to-decimal constructor.

## Important APIs/Data Structures
- `_Decimal64 __bid_floatunssidd(USItype x)`: exported conversion routine.
- `union decimal64`: used to move between raw BID64 bits and the language-level decimal type.
- `__bid64_from_uint32`: external helper that constructs a BID64 value from a 32-bit unsigned integer.

## Control Flow
Control flow is trivial. The function allocates a `union decimal64`, fills its integer field with the result of `__bid64_from_uint32(x)`, and returns the decimal view of that union.

## Dependencies
- Includes `bid_conf.h`, `bid_functions.h`, and `bid_gcc_intrinsics.h`.
- Depends on `USItype`, `union decimal64`, and `__bid64_from_uint32`.

## Integration Points
This symbol is one of libgcc's low-level numeric conversion hooks. GCC-generated code can call it whenever an unsigned 32-bit integer must be materialized as `_Decimal64`, while the actual encoding rules stay centralized in BID64 support code.

## Risks
- The implementation hardwires a 32-bit source helper; if `USItype` ever diverged from that width on a target, the abstraction would be stressed.
- All rounding, exponent selection, and special-value policy live in `__bid64_from_uint32`, so local review cannot validate those semantics.

## Test/Build Signals
- No standalone tests or assertions appear here.
- Build-time success requires the helper declaration and the decimal union layout from the BID headers.
- Numeric conversion test coverage should focus on boundary unsigned values such as `0` and `UINT32_MAX`.
