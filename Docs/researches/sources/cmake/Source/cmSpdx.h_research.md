# Research: sources/cmake/Source/cmSpdx.h
## Purpose
Defines CMake's in-memory SPDX/SBOM model: lightweight structs for SPDX elements, artifacts, relationships, agents, files, packages, snippets, and document roots.

## Important APIs/Data Structures
The file is centered on POD-like structs with `cm::optional` fields and a `Serialize(cmSbomSerializer&) const` method. Important data types include `cmSpdxElement` as the common base, `cmSpdxArtifact` and `cmSpdxSoftwareArtifact` for software nodes, `cmSpdxRelationship` and `cmSpdxLifecycleScopedRelationship` for graph edges, and `cmSbomDocument` as the top-level `@context` plus `@graph` container.

## Control Flow
There is no runtime logic here beyond type structure and virtual dispatch setup. Control flow is delegated to the serializers in `cmSpdx.cxx`, with inheritance determining which fields and `"type"` identifiers get emitted.

## Dependencies
Uses `std::string`, `std::vector`, `cm::optional`, and `cmSbomObject`. The forward declaration of `cmSbomSerializer` avoids binding the model to a specific output format.

## Integration Points
This header is the schema boundary between SBOM-producing code and serializer implementations. Any code constructing SPDX output must populate these structs and wrap nested nodes in `cmSbomObject`.

## Risks
The model is intentionally string-heavy and does not validate required/forbidden field combinations. Multiple enums and many optional members make it easy to form structurally inconsistent objects that compile but serialize into incomplete or invalid SPDX documents.

## Test/Build Signals
The main signal is type-checking: inheritance, virtual overrides, enum declarations, and `cmSbomObject` compatibility all compile together. There are no embedded assertions or validation hooks in the header itself.
