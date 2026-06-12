# Research: sources/ccache/src/third_party/tl-expected/CMakeLists.txt

## Purpose

This CMake file is the build-system registration shim for the vendored `tl-expected` dependency. It does not compile sources itself; instead, it declares the bundled dependency metadata and exposes the package as a header-only library to the surrounding build.

## Important APIs and Data Structures

- `register_dependency(TlExpected BUNDLED 1.1.0)` records the third-party package name, bundling mode, and version. Within the visible file, this is the primary dependency metadata declaration.
- `add_header_only_library(tlexpected DIR "${CMAKE_CURRENT_SOURCE_DIR}")` declares a target rooted at the current source directory and marks it as header-only, meaning consumers should receive include-path integration without object compilation.
- The key state in this file is therefore target metadata rather than code structures: logical dependency name (`TlExpected`), version (`1.1.0`), target name (`tlexpected`), and source/include root (`CMAKE_CURRENT_SOURCE_DIR`).

## Control Flow

1. The file registers the vendored dependency with the surrounding CMake helper layer by calling `register_dependency(...)`.
2. It then immediately declares the library target as header-only through `add_header_only_library(...)`.
3. No branching, source enumeration, tests, or install rules are present in this file, so all meaningful behavior depends on the imported helper macros/functions and the wider parent build.

## Dependencies

- This file depends on `register_dependency` and `add_header_only_library` already being defined by the parent CMake environment or included helper modules.
- It depends on the `tl-expected` headers living under `CMAKE_CURRENT_SOURCE_DIR`, because that directory is exported as the library root.
- It has no visible direct dependency on compiler features, link libraries, or generated files within this file itself.

## Integration Points

- The file integrates the vendored `tl-expected` package into the parent build graph as a named dependency and as an include-only target.
- Downstream targets can consume the resulting `tlexpected` target instead of manually wiring include directories for the third-party subtree.
- The explicit `BUNDLED` tag signals that this copy is managed inside the repository rather than discovered from the system package manager.

## Risks

- The file is intentionally thin, so correctness depends almost entirely on project-local CMake helper definitions. If either helper macro changes behavior, this dependency registration changes with it.
- Version metadata is duplicated here as `1.1.0`; if the vendored subtree is upgraded without updating this declaration, build metadata and the actual embedded code can drift.
- Because the library is declared header-only, any compile-definition or language-standard requirements of the underlying headers must be handled elsewhere in the parent build.

## Test and Build Signals

- A successful configure/build signal is that CMake accepts both helper invocations and emits a usable `tlexpected` target without attempting to compile sources from this directory.
- Failure at configure time would most likely appear as an unknown CMake command or missing helper definition rather than as a compiler error.
- The absence of local tests or compile rules in this file means validation should focus on whether dependent targets can include the vendored `tl-expected` headers after configuration.
