# Research: sources/cmake/Source/cmSourceFileLocationKind.h

## Purpose
Defines the small enum used to indicate whether a source-file location should be treated as user-ambiguous or already known.

## Important APIs/data structures
The sole data structure is `enum class cmSourceFileLocationKind` with values `Ambiguous` and `Known`.

## Control flow
There is no executable logic here; the enum guides constructor behavior in `cmSourceFileLocation` and indirectly in `cmSourceFile`.

## Dependencies
This header is standalone and intentionally minimal.

## Integration points
Used at source-file construction time to determine whether extension/path guessing should be performed later.

## Risks
Although tiny, this enum affects path-resolution semantics, so extending or reinterpreting it would have broad consequences.

## Test/build signals
Build signals are indirect: behavior should be observable in source-file location tests that pass `Known` versus `Ambiguous`.
