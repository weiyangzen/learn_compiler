# Research: sources/gcc/libgcc/config/libbid/_div_td.c

## Purpose
This file exposes the GCC runtime helper for decimal division on _Decimal128 values and forwards the real work to libbid.

## Important APIs/Data Structures
The main API is the exported helper in this file, with unions used to reinterpret decimal operands as BID encodings before calling `__bid128_div`.

## Control Flow
The helper decodes the two operands, calls `__bid128_div` on the BID payloads, and repacks the returned encoding into the public decimal type.

## Dependencies
Depends on the standard libbid wrapper headers and on the selected arithmetic primitive for numerical behavior, special values, and exception handling.

## Integration Points
These wrappers sit on the libgcc ABI boundary used by compiler-emitted decimal arithmetic calls.

## Risks
Any mismatch between the helper symbol and the declared scalar type would produce numerically wrong results without much local evidence.

## Test/Build Signals
Build signals are straightforward compilation against libbid headers. Runtime signals are correct library-based decimal arithmetic results for normal operands, zeros, infinities, and NaNs.
