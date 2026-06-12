# Research: sources/ccache/src/ccache/core/serializer.hpp
## Purpose
Provides the minimal abstract interface for objects that can report serialized size and write themselves into a byte buffer.

## Important APIs/Data Structures
- Pure virtual `uint32_t serialized_size() const`
- Pure virtual `void serialize(util::Bytes& output)`

## Control Flow
- This header has no runtime behavior; concrete serializers such as `Manifest` and `result::Serializer` implement the contract.

## Dependencies
- Depends only on `util::Bytes`, fixed-width integers, and spans.

## Integration Points
- Unifies the manifest and result serialization layers under one simple interface.

## Risks
- The interface does not prescribe append-vs-overwrite semantics for `output`, so callers and implementers must agree on buffer usage conventions.

## Test/Build Signals
- Small, stable abstraction; failures usually surface through concrete serializer tests rather than this file directly.
