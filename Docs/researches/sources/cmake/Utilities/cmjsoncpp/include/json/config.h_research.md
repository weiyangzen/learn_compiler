# Research: sources/cmake/Utilities/cmjsoncpp/include/json/config.h

## Purpose
`config.h` centralizes JsonCpp's compile-time configuration, ABI/export macros, integer typedefs, allocator/string aliases, stream aliases, and compatibility shims used across the public API.

## Important APIs/Data Structures
- Configuration macros:
  - `JSON_USE_EXCEPTION` defaults to `1`.
  - `JSON_USE_NULLREF` defaults to `1` for compatibility.
  - `JSON_API` selects dllexport/dllimport/visibility attributes.
  - `jsoncpp_snprintf` aliases either `msvc_pre1900_c99_snprintf` or `std::snprintf`.
  - `JSONCPP_OVERRIDE` and `JSONCPP_DEPRECATED(message)` are compatibility helpers, though CMake's vendored copy undefines deprecation markings afterward.
  - `JSON_USE_INT64_DOUBLE_CONVERSION` is enabled on newer Clang/GCC.
- Type aliases in `namespace Json`:
  - `Int`, `UInt`
  - optional `Int64`, `UInt64`, `LargestInt`, `LargestUInt`
  - `Allocator<T>`
  - `String`, `IStringStream`, `OStringStream`, `IStream`, `OStream`
- Legacy global aliases such as `JSONCPP_STRING` map to the Json namespace types.

## Control Flow
- The file is mostly preprocessor-driven:
  - chooses export attributes based on DLL build/import mode,
  - rejects unsupported old MSVC versions,
  - selects 64-bit integer support unless `JSON_NO_INT64` is defined,
  - chooses secure allocator or standard allocator based on `JSONCPP_USING_SECURE_MEMORY`.
- Public type aliases then normalize the rest of the library around those configuration decisions.

## Dependencies
- Includes standard headers for strings, streams, memory, traits, and integers.
- Includes `allocator.h` and `version.h` when not building the amalgamated header.
- Exposes `msvc_pre1900_c99_snprintf` declaration for old MSVC support.

## Integration Points
- Nearly every other JsonCpp header depends on this file either directly or indirectly.
- `forwards.h`, `value.h`, `reader.h`, and `writer.h` all use the typedefs and macros declared here.
- The vendored CMake copy explicitly disables deprecation annotations, which is an integration-specific divergence from upstream behavior.

## Risks
- Macro configuration affects ABI and behavior broadly; mismatched compile flags between library and consumers can cause subtle binary issues.
- The vendored undefinition of `JSONCPP_DEPRECATED` means downstream users in this tree lose deprecation warnings they might expect from upstream JsonCpp.
- Secure memory, exception policy, and 64-bit integer support are all compile-time decisions with cross-cutting runtime implications.

## Test/Build Signals
- The explicit compiler gating and export logic indicate this header is a major portability choke point.
- Because it defines `String` and stream aliases, many failures elsewhere can trace back to allocator or macro choices made here.
- The comment "no deprecations in CMake copy" is a strong signal that this vendored fork intentionally minimizes warning noise during project builds.
