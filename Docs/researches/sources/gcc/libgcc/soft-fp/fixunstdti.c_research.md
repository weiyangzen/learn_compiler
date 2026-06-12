# Research: sources/gcc/libgcc/soft-fp/fixunstdti.c

## Purpose
This file provides a fixed-128-bit wrapper around a wider decimal-to-`_BitInt` conversion routine, exposing `__bid_fixunstdti` for compiler-generated casts. It does not parse decimal operands itself; instead it asks the corresponding `__bid_*bitint` helper to fill a limb buffer and then reconstructs a `TItype` or `UTItype` return value.

## Important APIs/data structures
Important interfaces are the exported symbol, the externally declared `__bid_*bitint` worker, the `UBILtype rb[...]` scratch array, and `BITINT_END` plus `BIL_TYPE_SIZE` for reconstructing the final 128-bit integer. Local alias macros such as `__bid_fixtdbitint` and `__bid_fixunstdti` select BID versus DPD naming at compile time.

## Control flow
Control flow is straightforward: allocate a limb buffer sized for 128 bits, call the generic decimal-to-bitint worker with signed or unsigned precision encoded in the second argument, then stitch together the return value with a `BIL_TYPE_SIZE` switch. The only real branching is the compile-time `#if` ladder that handles 128-, 64-, and 32-bit limb types.

## Dependencies
It includes `soft-fp.h` and `bitint.h` and is gated by `defined(__BITINT_MAXWIDTH__) && defined(__SIZEOF_INT128__)`. Correctness depends entirely on the worker function and on the limb ordering macros from `bitint.h`.

## Integration points
The wrapper gives GCC's decimal floating helpers a standard 128-bit integer ABI without duplicating the full decimal parsing and scaling logic. When `ENABLE_DECIMAL_BID_FORMAT` is absent, the file remaps the symbol names to DPD implementations while preserving the external ABI.

## Risks
The main risk is reconstruction order: a wrong `BITINT_END` index or limb-width assumption would silently scramble the returned integer. The build is also sensitive to platforms that lack `__SIZEOF_INT128__`, because the wrapper intentionally does not provide a non-128-bit fallback ABI.

## Test/build signals
Build signals are explicit in the guard set `defined(__BITINT_MAXWIDTH__) && defined(__SIZEOF_INT128__)` and in the `#error Unsupported UBILtype` fallback. There are no local tests; the wrapper is expected to be exercised by decimal cast coverage and by successful cross-target compilation.
