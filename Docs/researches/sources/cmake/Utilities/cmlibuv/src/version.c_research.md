# Research: sources/cmake/Utilities/cmlibuv/src/version.c

## Purpose
Exposes libuv version metadata as a numeric `UV_VERSION_HEX` value and a compile-time-generated version string.

## Important APIs/data structures
- `uv_version(void)`: returns `UV_VERSION_HEX`.
- `uv_version_string(void)`: returns `UV_VERSION_STRING`, which expands either to `major.minor.patch` or `major.minor.patch-suffix` depending on `UV_VERSION_IS_RELEASE`.
- Preprocessor helpers: `UV_STRINGIFY`, `UV_VERSION_STRING_BASE`, `UV_VERSION_STRING`.

## Control flow
There is no runtime branching beyond the compile-time `#if UV_VERSION_IS_RELEASE` selection of the string literal. Both exported functions simply return constants derived from macros defined in `uv.h`.

## Dependencies
- Includes only `uv.h`.
- Depends on version macros being defined consistently by the libuv public headers/build configuration.

## Integration points
- Used by callers that need to report or gate behavior on the bundled libuv version.
- The returned string and integer must stay aligned with the headers and the build system’s selected libuv snapshot.

## Risks
- Any mismatch between header-defined version macros and the actually bundled implementation would be reported here unchanged.
- Consumers may parse `uv_version_string()` assuming release formatting; prerelease suffixes are possible when `UV_VERSION_IS_RELEASE` is false.

## Test/build signals
- This file is mostly a build-integrity signal: successful compilation confirms version macros are present.
- Runtime validation is trivial and typically covered by smoke tests that compare numeric and string versions against expected release metadata.
