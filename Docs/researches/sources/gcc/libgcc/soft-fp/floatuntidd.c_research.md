# Research: sources/gcc/libgcc/soft-fp/floatuntidd.c

## Purpose
This file is a fixed-128-bit front end for a broader decimal `_BitInt` conversion routine, exposing `__bid_floatunstidd` for signed or unsigned integers. It simply repackages a `TItype` or `UTItype` input into a `UBILtype` limb array and forwards the work to the matching `__bid_floatbitint*` implementation.

## Important APIs/data structures
The important interfaces are the exported symbol, the external `__bid_floatbitint*` worker declaration, the local limb buffer, and `BITINT_END` plus `BIL_TYPE_SIZE` to place the integer bits in target order. Alias defines such as `__bid_floattidd` to `__dpd_floattidd` preserve the external ABI across decimal encoding modes.

## Control flow
The function fills a small limb array from the incoming 128-bit integer with a compile-time branch on `BIL_TYPE_SIZE`, then calls the generic decimal `_BitInt` converter with precision `-128` for signed values or `128` for unsigned values. All rounding, overflow, and encoding decisions are intentionally delegated to the worker routine.

## Dependencies
It includes `soft-fp.h` and `bitint.h` and is guarded by `defined(__BITINT_MAXWIDTH__) && defined(__SIZEOF_INT128__)`. Correctness depends on `bitint.h` limb layout helpers matching the expectations of the downstream decimal conversion function.

## Integration points
These wrappers complete the runtime surface for converting conventional 128-bit integers into decimal floating formats, reusing the arbitrary-precision core instead of duplicating it. They are the decimal analog of the simpler binary integer-to-float wrappers elsewhere in the directory.

## Risks
The main local risk is mis-ordering limbs for a particular `BIL_TYPE_SIZE`, which would corrupt every forwarded value while still compiling cleanly. Secondary risk comes from assuming `__SIZEOF_INT128__` is available on all intended targets.

## Test/build signals
Build signals are the explicit feature guards `defined(__BITINT_MAXWIDTH__) && defined(__SIZEOF_INT128__)` and the `#error Unsupported UBILtype` fallback. There are no file-local tests; decimal conversion coverage must validate the forwarding path.
