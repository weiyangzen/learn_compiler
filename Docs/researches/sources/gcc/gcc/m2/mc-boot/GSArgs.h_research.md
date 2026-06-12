# Research: sources/gcc/gcc/m2/mc-boot/GSArgs.h

## Purpose
`GSArgs.h` defines the command-line argument interface exported by `GSArgs.cc`.

## Important APIs/Data Structures
The header declares `SArgs_GetArg(DynamicStrings_String *s, unsigned int n)` and `SArgs_Narg(void)`. It depends on `DynamicStrings_String` from `GDynamicStrings.h`.

## Control Flow
There is no executable flow here. The API shape makes argument retrieval explicit: callers ask for the count first or probe indices one at a time and inspect the boolean success result.

## Dependencies
The only additional include is `GDynamicStrings.h`.

## Integration Points
This header is the bridge between raw process arguments and the runtime’s dynamic-string ecosystem. Consumer modules can remain string-oriented without importing the Unix-argument layer directly.

## Risks
The interface does not document ownership or caching behavior for returned strings, so callers must infer that from the implementation. It also assumes positional integer indexing rather than iterator-style traversal.

## Test/Build Signals
This is a minimal auto-generated declaration header. Build validation is successful linkage against `GSArgs.cc` and the dynamic-string runtime.
