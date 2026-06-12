# Research: sources/ccache/src/ccache/compiler/msvc.hpp

## Purpose
`msvc.hpp` declares the MSVC-specific `/showIncludes` parsing and filtering helpers used by the ccache executable pipeline.

## Important APIs/data structures
- `std::vector<std::string_view> get_includes_from_msvc_show_includes(std::string_view file_content, std::string_view prefix);`
- `util::Bytes strip_includes_from_msvc_show_includes(const Context& ctx, util::Bytes&& stdout_data);`
- Forward declaration of `Context` keeps the header lightweight.

## Control flow
- This header only defines the interface. Runtime behavior is implemented in `msvc.cpp`.
- The API split reflects two stages: parse include paths for dependency hashing, then filter those lines from user-visible/cached stdout.

## Dependencies
- Includes `util/bytes.hpp` for byte-buffer transport.
- Uses standard `string_view` and `vector`.
- Depends on `Context` only by reference in the stripping function.

## Integration points
- Included from `ccache.cpp` to support MSVC and clang-cl execution paths.
- Suitable for direct unit tests around buffer parsing and filtering without importing broader compiler-execution logic.

## Risks
- The use of `std::string_view` in the include extraction API requires careful caller lifetime management.
- Any mismatch between localized prefix configuration and the parser contract can degrade dependency accuracy.

## Test/build signals
- Header-level impact is small but central for MSVC handling. Signature changes will propagate into main execution code and tests immediately.
