# Research: sources/ccache/src/ccache/util/memorymap.hpp
## Purpose
`MemoryMap` declares a move-only RAII abstraction for mapping file contents into memory with shared read/write access.

## Important APIs/Data Structures
Public operations are `map`, `ptr`, `unmap`, move construction, move assignment, and destruction. State is `m_ptr` plus either `m_size` on POSIX or a mapping handle on Windows.

## Control Flow
The header’s control flow is ownership-oriented: destruction always unmaps, move operations transfer mapping ownership, and `map` returns `tl::expected<MemoryMap, std::string>` instead of throwing.

## Dependencies
It depends on `noncopyable.hpp`, `tl::expected`, and standard size/string headers.

## Integration Points
Any code that wants to work against mapped file memory rather than read buffers can use this wrapper. It complements the descriptor- and file-oriented helpers elsewhere in util.

## Risks
The raw `void*` API exposes memory directly with no typed safety. Callers must ensure the mapped file size and lifetime remain valid for their usage.

## Test/Build Signals
Platform-specific state layout is encoded in the class definition, so both POSIX and Windows builds should validate move/unmap correctness.
