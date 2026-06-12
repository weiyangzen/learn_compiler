# Research: sources/cmake/Utilities/cmlibuv/src/unix/procfs-exepath.c

## Purpose
Implements `uv_exepath()` for `/proc/self/exe` platforms with the smallest possible procfs-based readlink strategy.

## Important APIs/Data Structures
- Single public function: `uv_exepath(char* buffer, size_t* size)`.
- Uses `readlink("/proc/self/exe", ...)` and normalizes the result into libuv's API contract by writing a trailing NUL and returning the actual byte count through `size`.

## Control Flow
- Validates `buffer`, `size`, and nonzero capacity.
- Reserves one byte for NUL termination by reading at most `*size - 1` bytes.
- On success, stores the read length, appends `'\0'`, updates `*size`, and returns `0`; otherwise returns `UV__ERR(errno)`.

## Dependencies
- Standard Unix interfaces: `readlink`, `unistd.h`.
- libuv error conversion macro `UV__ERR`.

## Integration Points
- Provides the executable-path implementation for Linux-style procfs environments that do not need platform-specific search-path fallbacks.
- Called through the public `uv_exepath()` API used by embedders and process-management code.

## Risks
- Truncation is possible if the caller-supplied buffer is too small; unlike some APIs, the function does not tell the caller the full required length.
- Entire behavior depends on `/proc/self/exe` existing and being readable, which is not universal even among Unix systems.
- No path canonicalization occurs beyond what procfs already exposes.

## Test/Build Signals
- Build signal is the very small dependency surface: any procfs-capable target with `readlink` can compile it.
- Runtime validation is straightforward: compare the reported path against the process image and confirm error behavior for zero-sized buffers.
- The file's compactness suggests it is intentionally selected only on targets where `/proc/self/exe` is the authoritative source.
