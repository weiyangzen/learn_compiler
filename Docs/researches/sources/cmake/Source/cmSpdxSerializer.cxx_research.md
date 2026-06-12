# Research: sources/cmake/Source/cmSpdxSerializer.cxx
## Purpose
Implements the JSON-backed SPDX serializer that turns `cmSbomObject` graphs into `Json::Value` trees and writes them to an output stream.

## Important APIs/Data Structures
`cmSpdxSerializer` stores mutable serializer state in `CurrentValue` and a `Json::StreamWriter`. `AddVisitable` serializes a nested `cmSbomObject` by temporarily moving out the parent value, while the two `AddVectorIfPresent` overloads handle object and string arrays.

## Control Flow
Construction configures a pretty-printing JSON stream writer. `WriteSbom` rejects null documents, asks the root object to serialize into `CurrentValue`, and writes the final JSON to the supplied stream. Nested object and vector paths repeatedly swap `CurrentValue` between parent and child scopes.

## Dependencies
Depends on `cmSpdxSerializer.h`, JsonCPP types, `cmSbomObject`, and move semantics from the standard library.

## Integration Points
Consumes the `Serialize` implementations from `cmSpdx.cxx` through the common `cmSbomSerializer` interface. This is the concrete backend that likely feeds file or stream output for SPDX SBOM generation.

## Risks
Repeated `AddString` calls overwrite prior values for the same key, so callers expecting multi-valued fields must use vector APIs instead. `BeginObject` and `BeginArray` simply replace `CurrentValue`, making the serializer stateful and non-reentrant; nested use only works because callers obey the `AddVisitable`/`AddVectorIfPresent` pattern.

## Test/Build Signals
Success depends on linking JsonCPP and on `cmSbomObject::Serialize` driving the interface correctly. The file filters null child objects and empty strings/vectors, which are good runtime signals but not a substitute for schema tests.
