# Research: sources/cmake/Utilities/cmcurl/lib/macos.h

## Purpose
`macos.h` exposes the macOS initialization shim behind a compile-time abstraction. It lets callers always invoke `Curl_macos_init()` while hiding whether a real macOS-specific implementation exists.

## Important APIs and Data Structures
- When `CURL_MACOS_CALL_COPYPROXIES` is defined, the header declares `CURLcode Curl_macos_init(void);`.
- Otherwise it defines `Curl_macos_init()` as a macro returning `CURLE_OK`.

## Control Flow
- There is no runtime logic in the header itself beyond macro substitution.
- Compile-time selection collapses the feature either into a real function call or a no-op success value.

## Dependencies
- The header includes `curl_setup.h` for `CURLcode` and feature macros.

## Integration Points
- Startup code can call `Curl_macos_init()` unconditionally without carrying its own platform ifdefs.
- `macos.c` is the backing implementation only for the enabled branch.

## Risks
- Macro/function duality can complicate debugging or symbol expectations if callers assume a linkable function always exists.
- Any caller relying on side effects must remember that non-macOS or differently configured builds reduce this to a no-op.

## Test/Build Signals
- `CURL_MACOS_CALL_COPYPROXIES` is the decisive build signal.
- The header is explicitly structured to keep call sites build-clean across macOS and non-macOS configurations.
