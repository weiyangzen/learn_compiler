# Research: sources/cmake/Source/cmFileSetMetadata.cxx

## Purpose
This file implements the metadata registry for file-set types and visibility. It provides canonical strings, descriptor lookup, dependency-mode selection, attribute queries, and name validation.

## Important APIs/Data Structures
- Visibility helpers: `VisibilityToName`, `VisibilityFromName`, `VisibilityIsForSelf`, and `VisibilityIsForInterface`.
- Predefined type constants: `HEADERS`, `SOURCES`, and `CXX_MODULES`.
- `FileSetDescriptors` is a static map from type name to `FileSetDescriptor`, defining lookup policy, supported dependency modes, defaults, and attributes.
- Query helpers include `GetFileSetDescriptor`, `GetDependencyMode`, `GetAttributes`, `IsFrameworkSupported`, `GetKnownTypes`, `IsKnownType`, and `IsValidName`.

## Control Flow
Most functions are thin lookups over the static descriptor map. The interesting control flow is in `VisibilityFromName`, which emits a fatal error through `cmMakefile` or `cmSystemTools::Error` on invalid input, and in `GetDependencyMode(type, requestedMode)`, which uses `lower_bound` on the ordered dependency set to select the requested or next-weaker supported mode.

## Dependencies
The file depends on `cmMakefile` and `cmMessageType` for diagnostics, `cmStringAlgorithms`/`cmSystemTools` for message building and fallback error handling, `cmsys::RegularExpression` for validating user-provided file-set names, and `<map>` for the descriptor registry.

## Integration Points
`cmFileSet` uses the visibility helpers and type constants directly. Other target/build-graph code can use the descriptor registry to decide inheritance, framework compatibility, and dependency behavior for a given file-set type.

## Risks
Unknown file-set types quietly fall back to default dependency behavior and empty attributes in some query helpers, so callers must decide whether silent fallback is acceptable. The descriptor ordering requirement for dependency modes is subtle and documented in the header, making it a maintenance hotspot.

## Test/Build Signals
Natural checks include valid/invalid visibility strings, descriptor lookup for each predefined type, framework compatibility flags, dependency-mode fallback behavior, and regex-based file-set name validation. Build sensitivity is low outside the static registry setup.
