# Research: sources/cmake/Source/cmSearchPath.h

## Purpose
Declares the container used by find-command infrastructure to build and filter ordered search paths.

## Important APIs/data structures
Defines `cmSearchPath` and its nested `PathWithPrefix` structure. Public methods cover extraction, raw-path addition, environment/CMake variable expansion, prefix-path handling, suffix multiplication, and read-only access to the generated path list.

## Control flow
The header shows a staged path-building model: accumulate candidate prefixes and direct paths, optionally add suffix variants, then extract effective paths while filtering ignored paths or ignored prefixes.

## Dependencies
Forward-declares `cmFindCommon` and uses STL sets, vectors, strings, and sizes.

## Integration points
`cmFindCommon` owns the broader search context, while `cmSearchPath` encapsulates the resulting ordered path set and its dedup semantics.

## Risks
The constructor comment makes it explicit that a null `cmFindCommon*` is only tolerated for STL compatibility, not real use. Most methods assume `FC` is valid and assert accordingly.

## Test/build signals
The public API is small and deterministic, which makes unit-style validation of path accumulation and extraction a natural fit.
