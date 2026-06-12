# Research: sources/ccache/src/ccache/util/bytes.hpp

## Purpose
Declares the owned contiguous byte container used across ccache for binary data.

## Important APIs/data structures
The central type is `util::Bytes`, storing `std::unique_ptr<uint8_t[]>`, `m_size`, and `m_capacity`. It exposes constructors from raw memory, spans, string views, and initializer lists, plus vector-like element access, iterators, capacity queries, `reserve`, `resize`, `insert`, and `erase`.

## Control flow
The header provides many inline trivial operations and emphasizes that `resize` does not initialize new bytes. It is designed to be passed around as a binary blob with minimal copies.

## Dependencies
Depends on standard integer, memory, span, and string-view facilities.

## Integration points
Used pervasively by file I/O, IPC, remote storage protocols, and cache-entry handling. Utility conversion helpers in `conversion.hpp` also bridge between `Bytes` and string-like views.

## Risks
The interface looks vector-like but differs in initialization guarantees, so callers must not assume C++ container defaults. Pointer and iterator stability also follow custom semantics because storage is manually managed.

## Test/build signals
The extensive inline API suggests performance-sensitive hot-path use. Comments clearly describe the rationale for not using `std::vector<uint8_t>`, which is important architectural context.
