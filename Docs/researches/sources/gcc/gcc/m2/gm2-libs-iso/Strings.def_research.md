# Research: sources/gcc/gcc/m2/gm2-libs-iso/Strings.def

## Purpose
`Strings` exists to facilities for manipulating strings.

## Important APIs/data structures
- Type layer: `String1, destination, CompareResults, difference`.
- Procedure/API entry points: `Length`, `Assign`, `Extract`, `Delete`, `Insert`, `Replace`, `Append`, `Concat`, ....
- Source comments highlight: `Length` Returns the length of stringVal (the same value as would be returned by the pervasive function LENGTH).; `CanDeleteAll` Returns TRUE if there are numberToDelete characters starting at startIndex and within the stringLength of some string; otherwise returns FALSE.; `Compare` Returns less, equal, or greater, according as stringVal1 is lexically less than, equal to, or greater than stringVal2.; `Equal` Returns Strings.Compare(stringVal1, stringVal2) = Strings.equal.

## Control flow
- The interface is organized in source order around `Length, Assign, Extract, Delete, Insert, Replace, Append, Concat, CanAssignAll, CanExtractAll, ...`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `Length, CanDeleteAll, Compare, Equal, Capitalize` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-iso` indicates the interface is part of the ISO-facing library surface and is expected to compose with adjacent ISO modules.

## Integration points
- `Strings` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.
- External code binds to the interface through `Length, Assign, Extract, Delete, Insert, Replace, Append, Concat, ...` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.
- Opaque or underspecified types such as `String1, CompareResults` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The header identifies this as standards-derived API surface, which is a strong build signal that compatibility testing against ISO Modula-2 behavior matters.
- A basic regression harness would at minimum compile a client that imports `Strings` and touches representative entry points such as `Length, Assign, Extract, Delete, Insert, ...`.
