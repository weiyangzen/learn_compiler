# Research: sources/gcc/libdecnumber/decSingleSymbols.h

## Purpose
This header remaps the `decSingle` symbol set for libgcc-internal builds.

## Important APIs/Data Structures
There are no data structures. The remap list covers the non-arithmetic `decSingle` API: string and packed/BCD conversions, widening, coefficient/exponent accessors, display helpers, radix/version queries, and zero construction.

## Control Flow
All behavior is preprocessor-based under `IN_LIBGCC2`. The file rewrites public names to `__decSingle*` variants when GCC wants private linkage.

## Dependencies
It depends on `IN_LIBGCC2` and is normally included from `decSingle.h`.

## Integration Points
This header keeps the single-format wrapper consistent with the same namespace-separation strategy used by `decNumber`, `decQuad`, and DPD-format modules.

## Risks
Because `decSingle` has a smaller API than `decQuad`, the header is simpler, but it still must be manually updated when new helpers are added. Missing a rename here would expose mixed namespaces.

## Test/Build Signals
The practical validation path is libgcc linking and symbol export inspection. The `#ifdef IN_LIBGCC2` block is the only in-file build switch.
