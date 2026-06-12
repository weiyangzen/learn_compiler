# Research: sources/gcc/libgcc/soft-fp/extended.h

## Purpose
This header defines the IEEE extended precision layout used by GCC's `soft-fp` runtime for `extended.h`. It supplies compile-time constants, storage layout, and format-specific macro adapters so the `.c` entry points can reuse the generic arithmetic and conversion engine from `soft-fp.h`.

## Important APIs/data structures
Key items are `*type` typedefs, `_FP_UNION_E`, and front-end macros such as `_FP_FRACTBITS_E`, `_FP_FRACTBITS_DW_E`, `_FP_FRACTBITS_E`, `_FP_FRACTBITS_DW_E`, `_FP_FRACBITS_E`, `_FP_FRACXBITS_E`, `_FP_WFRACBITS_E`, and `_FP_WFRACXBITS_E`. These macros bind the generic `_FP_*` helpers to the limb count, exponent width, fraction width, packing rules, and comparison/conversion entry points for this format.

## Control flow
Most of the logic is compile-time rather than runtime. The header branches on `_FP_W_TYPE_SIZE` to choose one-word versus multiword fraction storage, and on `__BYTE_ORDER` to lay out the bitfields correctly for target endianness.

## Dependencies
It depends on preprocessor contracts established by `soft-fp.h`, including `_FP_DECL`, raw/canonical pack-unpack helpers, work-bit constants, and target-provided multiplication or division meat macros where arithmetic is supported. Observed conditional hooks include `SOFT_FP_EXTENDED_H`, `_FP_W_TYPE_SIZE < 32`, `_FP_W_TYPE_SIZE < 64`, and `__BYTE_ORDER == __BIG_ENDIAN`.

## Integration points
Compilation units in `libgcc/soft-fp` include this header to implement ABI helpers for IEEE extended precision. The exported wrappers call macros like `FP_UNPACK_*`, `FP_PACK_*`, `FP_TO_INT_*`, and comparison or arithmetic adapters defined here rather than touching the bit layout directly.

## Risks
The main risks are architecture sensitivity and hidden macro coupling: an incorrect `_FP_W_TYPE_SIZE`, byte-order definition, or target meat macro breaks every wrapper that includes this header. The union-based layout also makes the code sensitive to compiler bitfield rules and mode support.

## Test/build signals
Build signals are mostly compile-time: the file raises `#error` when `_FP_W_TYPE_SIZE < 32`, and its internal branches show which word sizes the maintainers expect. There are no standalone tests in the file; validation comes from the arithmetic/conversion wrappers that include it and from successful target builds.
