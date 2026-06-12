# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_debug.h

## Purpose
This header defines the internal debugging macro surface for nghttp2. It gives implementation files a single `DEBUGF(...)` macro that either expands to a real variadic printer in debug builds or disappears entirely in normal builds.

## Important APIs/Data Structures
- `DEBUGF(...)`: macro wrapper used throughout nghttp2 internals for trace logging.
- `nghttp2_debug_vprintf(const char *format, ...)`: debug-build-only variadic printer declaration.
- `nghttp2_set_debug_vprintf_callback(...)`: declared via included public headers and implemented in `nghttp2_debug.c`; the header participates by exposing the callback-aware debug macro pattern.

## Control Flow
The compile-time branch is the central behavior. With `DEBUGBUILD`, `DEBUGF` becomes a direct call to `nghttp2_debug_vprintf`. Without it, the macro expands to an empty do-while block, removing all debug callsites from runtime flow while preserving syntactic validity in conditional contexts.

## Dependencies
- `<nghttp2/nghttp2.h>` for the callback type and related declarations.
- Optional `config.h` for build-system feature definitions.

## Integration Points
- `nghttp2_frame.c` and `nghttp2_hd.c` include this header and rely on `DEBUGF` for instrumentation around packing, padding, and HPACK transitions.
- `nghttp2_debug.c` provides the matching runtime implementation when debugging is enabled.

## Risks
- Debug behavior is entirely compile-time gated, so developers can mistakenly assume runtime configurability in release builds.
- Variadic macro use is pervasive; if the declaration and implementation drift, many internal files would fail to build.

## Test/Build Signals
- The header’s primary signal is build-configuration sensitivity. Successful compilation in both debug and non-debug modes is the key validation.
- Because `DEBUGF` erases to nothing outside debug builds, tests that assert on log emission must be gated on build configuration.
