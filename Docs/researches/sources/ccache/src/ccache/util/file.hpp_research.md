# Research: sources/ccache/src/ccache/util/file.hpp
## Purpose
This header declares the util layer’s core filesystem I/O helpers: copying, reading, writing, traversal, timestamp updates, removal, and preallocation. It defines the public contract that `file.cpp` implements.

## Important APIs/Data Structures
Key enums are `WriteFileMode`, `LogFailure`, and `ViaTmpFile`, which steer unlink behavior, logging behavior, and atomic temp-file copy behavior. `TraverseDirectoryVisitor` and `DataReceiver`-based read functions expose callback-based streaming, while templated `read_file` and `read_file_part` support binary and text return types.

## Control Flow
The header itself is declarative. The main inline behavior is `likely_size_on_disk`, which rounds up to a 4 KiB block size estimate. Runtime control flow for the rest is delegated to `file.cpp`.

## Dependencies
It depends on `bytes.hpp`, `direntry.hpp`, `time.hpp`, `types.hpp`, and `tl::expected` to express byte containers, metadata, timestamp types, callback types, and error-return contracts.

## Integration Points
Nearly every cache/storage helper can call into this API for durable file operations. The declaration set is also consumed by higher-level lock, logging, temp-file, and cache-maintenance code.

## Risks
The header exposes platform-sensitive behavior such as UTF-16 BOM conversion on Windows, NFS-safe deletion, and timestamp handling. Callers need to choose the correct write and removal modes because semantics differ materially.

## Test/Build Signals
Templates require instantiation coverage in `file.cpp`. Build signals include `tl::expected` usage, `std::filesystem` dependence, and platform-specific behavior hidden behind the implementation.
