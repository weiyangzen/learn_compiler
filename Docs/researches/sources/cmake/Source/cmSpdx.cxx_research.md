# Research: sources/cmake/Source/cmSpdx.cxx
## Purpose
Implements the concrete SPDX/SBOM object serialization layer for CMake's SPDX model by mapping enum values to SPDX strings and filling a `cmSbomSerializer` with object fields.

## Important APIs/Data Structures
`to_string(...)` overloads translate `HashAlgorithmId`, SPDX relationship/scope/type enums, file kinds, and software purpose enums into schema strings. Every SPDX struct from `cmSpdx.h` implements `Serialize(cmSbomSerializer&) const`, and the file uses the local `SerializeIfPresent` helper to skip absent optional strings.

## Control Flow
Each `Serialize` method usually calls its base-class serializer first, then overwrites the `"type"` field with the derived type and emits optional scalar fields, nested `cmSbomObject` values, or vectors. `cmSbomDocument::Serialize` is the root entry point and defaults `@context` to the SPDX 3.0.1 JSON-LD context when `Context` is unset.

## Dependencies
Depends on `cmSpdx.h` for the object model, `cmSbomSerializer.h` for the visitor target, `cm::optional`, and standard exceptions for invalid enum handling.

## Integration Points
Pairs directly with `cmSpdxSerializer` or any other `cmSbomSerializer` implementation. The field names emitted here are the contract consumed by JSON output, downstream SBOM tooling, and any code assembling `cmSbomObject` graphs.

## Risks
Unknown enum values throw `std::invalid_argument`, so malformed internal state becomes a runtime failure. Repeated `AddString` calls for keys like `sbomType` and `software_AdditionalPurpose` depend on serializer behavior; with the current JSON serializer they collapse to the last value instead of preserving multiples, which is a likely schema-loss bug.

## Test/Build Signals
There are no direct tests in this file. Build-time coverage comes from exhaustive `switch` handling for the current enums and from successful compilation against the serializer/object interfaces; runtime confidence depends on SBOM serialization paths exercising every derived type.
