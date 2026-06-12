# Research: sources/ccache/src/ccache/compiler/clang.hpp

## Purpose
`clang.hpp` declares the Clang-specific CUDA preprocessing helper used by ccache’s main execution path.

## Important APIs/data structures
- `std::vector<std::string> split_preprocessed_file_from_clang_cuda(const std::filesystem::path& path);`

## Control flow
- The header contains declarations only. Runtime flow is delegated to `clang.cpp`.
- Its single function is designed to be called after a preprocessed file has already been generated on disk.

## Dependencies
- Uses standard library `filesystem`, `string`, and `vector`.
- Namespaces the API under `compiler` to keep compiler-family helpers grouped.

## Integration points
- Included by `ccache.cpp` for Clang CUDA handling.
- Can be included by tests targeting chunk-splitting behavior without importing other compiler-family logic.

## Risks
- Minimal surface area; the main concern is that the declaration remains aligned with `clang.cpp` and callers’ expectations about returned chunk ordering and newline preservation.

## Test/build signals
- Since the header exposes one narrow API, unit tests can target it directly.
- Any signature change here will immediately affect the main ccache translation unit and associated tests.
