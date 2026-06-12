# Research: sources/gcc/libdecnumber/decPackedSymbols.h

## Purpose
This header provides libgcc-specific symbol remapping for the packed-decimal conversion entry points.

## Important APIs/Data Structures
There are no data structures. The only API surface is the conditional macro remap of `decPackedFromNumber` and `decPackedToNumber` to `__decPackedFromNumber` and `__decPackedToNumber`.

## Control Flow
Behavior is preprocessor-only. When `IN_LIBGCC2` is absent, the header is inert; when present, all references to the packed conversion routines are rewritten at compile time.

## Dependencies
The file depends on the `IN_LIBGCC2` build define and is normally included from `decPacked.h`.

## Integration Points
It keeps packed-decimal support compatible with libgcc’s internal namespace policy, matching the pattern used by the other decimal symbol headers.

## Risks
Because only two functions are remapped, any future API expansion would require manual updates. A mismatch between declarations and remaps would show up as link-time inconsistency rather than compile-time failure.

## Test/Build Signals
The sole build signal is the `#ifdef IN_LIBGCC2` guard. Successful isolated symbol export in libgcc builds is the practical validation path.
