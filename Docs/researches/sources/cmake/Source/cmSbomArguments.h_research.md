# Research: sources/cmake/Source/cmSbomArguments.h

## Purpose
Declares a reusable argument bundle for SBOM-capable commands built on top of project-info arguments.

## Important APIs/data structures
Defines `cmSbomArguments`, its `SbomFormat` enum, the templated `Bind` helpers for `cmArgumentParser`, the `Format` field, and the validation/getter methods implemented in the `.cxx`.

## Control flow
The header encodes parser binding order: SBOM package name is wired through the base `cmProjectInfoArguments`, then `FORMAT` is bound, then common project-info arguments are added. `CommandName()` identifies the argument context as `SBOM`.

## Dependencies
Depends on `cmArgumentParser`, parser type helpers, `cmProjectInfoArguments`, and CMake’s string-view/type-trait support.

## Integration points
Designed to be inherited or embedded by commands that need a standard SBOM option set and validation routine.

## Risks
The templated parser-binding API is flexible but can obscure which fields are required at specific call sites. Format handling is enum-based, so extending supported formats requires touching this interface and its implementation together.

## Test/build signals
The explicit `extern template` declaration is a build signal intended to centralize template instantiation and reduce duplication.
