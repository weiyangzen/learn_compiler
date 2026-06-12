# Research: sources/ccache/src/ccache/compiler/clang.cpp

## Purpose
`clang.cpp` provides a focused helper for splitting a Clang CUDA preprocessed file into architecture-specific chunks. `ccache.cpp` uses it to hash each chunk independently when Clang emits concatenated CUDA preprocessing output.

## Important APIs/data structures
- `std::vector<std::string> split_preprocessed_file_from_clang_cuda(const fs::path& path)`: the only exported function.
- Local variables:
  - `std::ifstream infile`: file reader.
  - `std::string delimiter`: first-line delimiter token that separates CUDA chunks.
  - `std::vector<std::string> chunks`: accumulated per-architecture/preprocessed segments.

## Control flow
- Opens the supplied file path with `std::ifstream`.
- On open failure, logs the error and returns an empty vector.
- Reads the first line as the chunk delimiter; if that read fails, returns an empty vector.
- Seeds `current_part` with the delimiter line, then iterates through all remaining lines:
  - if a line equals the delimiter, it closes the current chunk and starts a new one;
  - otherwise it appends the line plus newline to the current chunk.
- Pushes the trailing chunk if non-empty and returns the vector.

## Dependencies
- Includes `clang.hpp` for the declaration.
- Uses `ccache/util/filesystem.hpp`, `format.hpp`, and `logging.hpp`.
- Depends on standard iostream/file APIs and `errno`/`strerror` for diagnostics.

## Integration points
- Called by `ccache.cpp:get_result_key_from_cpp` when handling Clang CUDA preprocessing output captured to a temporary file.
- The returned strings are written into temporary chunk files and passed back through the general preprocessed-file hashing path.

## Risks
- The algorithm assumes the first line is a reliable delimiter and that exact line repetition marks chunk boundaries; any upstream format change in Clang CUDA output can break chunk detection silently.
- The entire file is loaded chunk-by-chunk into memory as strings, which is simple but can be expensive for large CUDA preprocessing output.

## Test/build signals
- This helper is deterministic and side-effect-light apart from logging, which makes it suitable for unit tests with synthetic CUDA preprocessed files.
- Build success depends only on standard library file I/O and the shared utility headers, so failures are likely semantic rather than linkage-related.
