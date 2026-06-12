# Research: sources/ccache/src/ccache/util/bytes.cpp

## Purpose
Implements the mutable byte-buffer operations for `util::Bytes`.

## Important APIs/data structures
Implements copy/move operations, assignment from spans and string views, bounds-checked `at`, capacity management via `reserve`, content mutation via `insert`, `push_back`, `resize`, and `erase`, plus an internal helper `assign_from_data`.

## Control flow
The file treats `Bytes` like a vector-like container optimized for raw byte I/O. Capacity growth is manual, inserts and erases use `memcpy`/`memmove`, and `resize` deliberately leaves new bytes uninitialized for performance.

## Dependencies
Depends on standard memory primitives and `ASSERT` support only indirectly through the header include set.

## Integration points
`Bytes` is used throughout storage, IPC, and file helpers as the project’s standard owned byte container. Protocol framing and cache entry I/O both depend on these mutation semantics.

## Risks
Uninitialized growth is intentional but dangerous if callers assume zero-filled buffers. Manual memory movement makes correctness sensitive to offset calculations and aliasing assumptions.

## Test/build signals
The class exists specifically to avoid extra zero-filling and copies compared with `std::vector<uint8_t>`, which is a performance-design signal. It is core utility infrastructure, so broad integration coverage is likely.
