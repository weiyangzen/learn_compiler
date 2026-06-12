# Research: sources/gcc/libgcc/config/libbid/_udi_to_sd.c

## Purpose
This file is a thin libgcc/libbid adapter that lifts an unsigned 64-bit integer into decimal32 BID encoding. It gives GCC a stable helper symbol while deferring decimal semantics to libbid.

## Important APIs/Data Structures
The exported helper is `__bid_floatunsdisd`. It uses local unions such as `union decimal32`, `union decimal64`, `union decimal128`, or `union float128` to reinterpret `UDItype` or `_Decimal32` values as BID payloads before or after calling `__bid64_from_uint64 + __bid64_to_bid32`.

## Control Flow
Control flow is linear: decode the source into a union or temporary payload, invoke `__bid64_from_uint64 + __bid64_to_bid32`, then repack the result into the destination scalar type and return it.

## Dependencies
Depends on `bid_conf.h`, `bid_functions.h`, and `bid_gcc_intrinsics.h`, plus the selected width-specific BID conversion primitive.

## Integration Points
Integrated into compiler lowering for decimal casts and cross-domain conversions when the target needs a runtime helper call.

## Risks
Most semantic risk lives in the chosen helper routine and union layout assumptions. Local risk is ABI drift: the wrong helper name, wrong intermediate width, or wrong mode guard would silently route conversions through an incompatible path.

## Test/Build Signals
Build signals are successful inclusion of the libbid headers and any relevant mode guards such as HF, TF, or XF support. Runtime signals are cast behavior that matches the underlying BID library semantics.
