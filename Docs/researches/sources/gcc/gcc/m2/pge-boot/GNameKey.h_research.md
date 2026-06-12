# Research: sources/gcc/gcc/m2/pge-boot/GNameKey.h

## Purpose
This header declares a bootstrap string-interning service that maps names to integer keys and back again. It is used as a lightweight symbol/name table with process-lifetime entries.

## Important APIs/data structures
- `NameKey_Name` is an unsigned integer key type; `NameKey_NulName` is the distinguished zero key.
- `NameKey_MakeKey` and `NameKey_makekey` intern Modula-style bounded strings or raw C strings.
- `NameKey_GetKey`, `LengthKey`, `KeyToCharStar`, and `CharKey` expose reverse lookup.
- `NameKey_IsKey`, `WriteKey`, and `IsSameExcludingCase` provide lookup, rendering, and case-insensitive comparison helpers.

## Control flow
The documented usage is straightforward: callers intern names once, keep the returned numeric key for later comparison/storage, and recover the original string only when needed. Keys are intended to remain valid for the duration of compilation/runtime bootstrap.

## Dependencies
- `GSYSTEM.h`
- `stdbool.h`

## Integration points
- Compiler or runtime components that need compact stable identifiers can store `NameKey_Name` values instead of duplicating strings.
- `GOutput` consumes `NameKey_WriteKey`/`KeyToCharStar` to render names.

## Risks
- The API implies process-lifetime storage and no scope management, so users must accept monotonically growing intern state.
- `NameKey_NulName` is overloaded as both a sentinel and a valid "no name" result for NULL input.
- The interface does not expose any iteration or deletion, so all lifecycle assumptions are global and permanent.

## Test/build signals
- The comments explicitly describe process-lifetime keys, which is a strong hint that intentional leaks or permanent arenas are part of the design.
- The presence of both bounded-array and C-string entry points suggests tests should cover both calling conventions.
