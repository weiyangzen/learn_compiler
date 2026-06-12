# Research: sources/cmake/Source/cmSbomSerializer.h

## Purpose
Declares the abstract serializer interface for writing SBOM object graphs.

## Important APIs/data structures
Defines `cmSbomSerializer` with lifecycle hooks (`BeginObject`, `EndObject`, `BeginArray`, `EndArray`), content methods (`AddReference`, `AddString`, `AddVisitable`, vector adders), and `WriteSbom`.

## Control flow
The class is a pure interface except for no-op default object/array hooks. Concrete serializers are expected to consume `cmSbomObject` trees by walking them through these callbacks.

## Dependencies
Uses standard strings/vectors and `cm::optional` indirectly through consumers; forward-declares `cmSbomObject`.

## Integration points
`cmSbomObject` serialization is coupled directly to this interface, so all concrete SBOM output formats must implement these methods.

## Risks
The interface is broad but minimally constrained, leaving ordering and structural correctness to implementers. Because the object/array hooks default to no-op, incomplete serializer implementations can compile while silently omitting structure.

## Test/build signals
The pure virtual methods make it clear that build coverage depends on concrete subclasses elsewhere; this header mainly establishes the contract those subclasses must satisfy.
