# Research: sources/gcc/libgcc/config/libbid/_td_to_usi.c

## Purpose
This file is a thin libgcc/libbid adapter that converts a decimal128 input into an unsigned 32-bit integer. It gives GCC a stable helper symbol while deferring decimal semantics to libbid.

## Important APIs/Data Structures
The exported helper is `__bid_fixunstdsi`. It uses local unions such as `union decimal32`, `union decimal64`, `union decimal128`, or `union float128` to reinterpret `_Decimal128` or `USItype` values as BID payloads before or after calling `__bid128_to_uint32_xint`.

## Control Flow
Control flow is linear: decode the source into a union or temporary payload, invoke `__bid128_to_uint32_xint`, then repack the result into the destination scalar type and return it. Unsigned integer variants additionally map the BID library’s NaN sentinel result back to zero before returning.

## Dependencies
Depends on `bid_conf.h`, `bid_functions.h`, and `bid_gcc_intrinsics.h`, plus the selected width-specific BID conversion primitive.

## Integration Points
Integrated into compiler lowering for decimal casts and cross-domain conversions when the target needs a runtime helper call.

## Risks
Most semantic risk lives in the chosen helper routine and union layout assumptions. Local risk is ABI drift: the wrong helper name, wrong intermediate width, or wrong mode guard would silently route conversions through an incompatible path.

## Test/Build Signals
Build signals are successful inclusion of the libbid headers and any relevant mode guards such as HF, TF, or XF support. Runtime signals are cast behavior that matches the underlying BID library semantics.
