# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/version.h

## Purpose
This header publishes liblzma version information in both compile-time and runtime forms so applications can reason about API/ABI expectations and display the active library version.

## Important APIs/data structures
It defines `LZMA_VERSION_MAJOR`, `LZMA_VERSION_MINOR`, `LZMA_VERSION_PATCH`, `LZMA_VERSION_STABILITY`, the encoded integer macro `LZMA_VERSION`, and string macro `LZMA_VERSION_STRING`. Runtime accessors are `lzma_version_number()` and `lzma_version_string()`.

## Control flow
Everything is compile-time except the two runtime accessors. The macros assemble a numeric format `xyyyzzzs` and a human-readable version string from the major/minor/patch/stability/commit components. Conditional compilation selects the stability suffix and can omit the runtime functions in resource-compiler contexts.

## Dependencies
The file depends on integer macros provided by the umbrella header and on the `LZMA_API` export machinery. No other liblzma submodule dependencies are required.

## Integration points
Applications can compare compile-time `LZMA_VERSION` with runtime `lzma_version_number()` to detect skew between the headers they built against and the library they loaded. Other headers do not depend directly on this file’s contents beyond inclusion through `lzma.h`.

## Risks
The main risk is assuming compile-time and runtime versions always match. The header explicitly supports that comparison because mismatch is expected to happen in deployed systems. Stability encoding is also part of the contract, not just human-readable decoration.

## Test/build signals
Useful signals are numeric/string consistency tests and checks that the exported runtime values match the macros used to build the library. Packaging/ABI validation is more important here than algorithmic testing.
