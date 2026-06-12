# Research: sources/cmake/Source/cmSbomObject.h

## Purpose
Provides a small type-erased object container used to represent SBOM nodes that can serialize themselves through a `cmSbomSerializer`.

## Important APIs/data structures
Defines `SerializeDispatch` overloads, `ObjectInterface`, stack/heap storage models under `impl::Storage`, `ObjectStorage`, `cmSbomObject`, and the `insert_back` helper for vectors of `cmSbomObject`.

## Control flow
`cmSbomObject` stores an erased value in an inline buffer when it fits, otherwise on the heap. Copy/move operations are delegated through `ObjectInterface`. Serialization dispatches by concrete stored type: normal objects serialize as nested objects, pointer-like SBOM objects emit references via `SpdxId`, and `nullptr` serializes as no-op.

## Dependencies
Uses type-trait utilities from `cm`, STL memory/vector/string headers, and the abstract `cmSbomSerializer` interface.

## Integration points
This header is an infrastructure layer for building SBOM document trees without hard-coding one concrete variant type. Serializers consume the erased objects through `Serialize`.

## Risks
The type-erasure API uses unchecked casts (`CastUnchecked`), so safety depends entirely on external knowledge of the stored type. The pointer serialization overload assumes pointee types expose `SpdxId`, which is a convention rather than an enforced interface.

## Test/build signals
Being header-only and template-heavy, verification comes from compile-time instantiation and serializer/document tests that exercise stack vs heap storage, copy/move, null handling, and pointer-reference serialization.
