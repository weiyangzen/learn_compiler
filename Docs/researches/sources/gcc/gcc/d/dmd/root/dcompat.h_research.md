# Research: sources/gcc/gcc/d/dmd/root/dcompat.h

## Purpose
Defines C++ compatibility types that mirror D runtime-facing layouts such as slices, strings, `size_t`, and `bool`.

## Important APIs/data structures
`DArray<T>` models a D slice with `length` and `ptr`. `DString` is a `DArray<const char>` convenience type. The header also defines ABI-sensitive aliases `d_size_t` and `d_bool` using platform/version conditionals.

## Control flow
There is no runtime behavior beyond construction. The important flow is ABI conformance: other headers embed these types directly and depend on them matching D frontend/runtime expectations on each target.

## Dependencies
Depends on `dsystem.h` for system integer and platform macros.

## Integration points
This header sits under almost everything in the subset: identifiers, globals, arrays, tokens, visitors, memory helpers, and source-location support all use `DArray`, `DString`, `d_size_t`, or `d_bool`.

## Risks
The platform/version conditionals are easy to get wrong and directly affect mangling and layout. A bad `d_size_t` or `d_bool` choice would break ABI compatibility in subtle, cross-module ways.

## Test/build signals
Signals include correct mangling/layout on affected Apple/OpenBSD/version-specific cases and clean interop between C++ front-end structs and D expectations.
