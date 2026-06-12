# Research: sources/gcc/libgcc/config/libbid/_usi_to_td.c

## Purpose
This file exports `__bid_floatunssitd`, the libgcc helper that converts `USItype` to `_Decimal128`. It is the widest unsigned-integer decimal conversion wrapper in this subset and delegates the real encoding work to the BID128 constructor.

## Important APIs/Data Structures
- `_Decimal128 __bid_floatunssitd(USItype x)`: public conversion symbol.
- `union decimal128`: converts between raw BID128 storage and `_Decimal128`.
- `__bid128_from_uint32`: external constructor for unsigned 32-bit input.

## Control Flow
The implementation is direct: call `__bid128_from_uint32(x)`, place the resulting BID128 bits into `union decimal128`, and return the decimal member. There is no local branching or intermediate narrowing/widening.

## Dependencies
- Includes `bid_conf.h`, `bid_functions.h`, and `bid_gcc_intrinsics.h`.
- Depends on the shared BID128 constructor and the decimal128 union definition.

## Integration Points
This helper is part of libgcc's decimal runtime ABI. It lets the compiler lower integer-to-`_Decimal128` conversions to a stable symbol while reusing the central BID128 constructor.

## Risks
- The function assumes the external helper fully covers exponent, precision, and any status-flag policy.
- ABI correctness depends on `union decimal128` preserving the target's decimal128 storage format exactly.

## Test/Build Signals
- No local feature guards or tests.
- Build requires `__bid128_from_uint32` to be linked from the same libbid configuration.
- Runtime tests should target small integers, powers of ten, and `UINT32_MAX` to confirm exact representation behavior.
