# Research: sources/cmake/Source/cmRuntimeDependencyArchive.h

## Purpose
Declares the runtime dependency archive/coordinator that tracks inputs, filters, discovered paths, and scanner selection.

## Important APIs/data structures
The class surface includes setup (`Prepare`), scanning (`GetRuntimeDependencies`), result accessors, tool-query helpers, and filtering predicates. Important stored data includes regex vectors, file allow/deny lists, the resolved/unresolved collections, and the `cmBinUtilsLinker` strategy object.

## Control flow
The header models a two-phase lifecycle: initialize with search/filter state, call `Prepare` to bind a platform scanner, then run dependency collection and inspect accumulated results.

## Dependencies
Uses STL containers, `cmsys::RegularExpression`, and the abstract `cmBinUtilsLinker` interface. `cmExecutionStatus` and `cmMakefile` are forward-declared because the class reports errors through interpreter state.

## Integration points
Callers supply search directories, bundle executable information, and regex/file filters, then consume the discovered dependency sets after scanning.

## Risks
The public API exposes mutable operational state over several calls, so misuse of call order is possible if `Prepare` is skipped. The result collections preserve multiple matches and rpaths, which is useful but means consumers must understand non-uniqueness semantics.

## Test/build signals
The existence of `PlatformSupportsRuntimeDependencies` and the strategy pointer indicate that platform-selection and preparation are intended to be validated independently from deep scan behavior.
