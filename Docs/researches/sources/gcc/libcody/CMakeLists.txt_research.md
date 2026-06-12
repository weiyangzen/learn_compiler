# Research: sources/gcc/libcody/CMakeLists.txt

## Purpose
This top-level CMake file defines how `libcody` is configured and built under CMake. It supports standalone builds and in-tree LLVM-style builds, derives version/revision metadata, configures warning and exception settings, and assembles the static library source list.

## Important APIs/Data Structures
- Project/build configuration commands: `cmake_minimum_required`, `project`, `option`, `include`, `add_library`, `install`.
- Build options: `CODY_CHECKING`, `CODY_WITHEXCEPTIONS`, `LIBCODY_STANDALONE_BUILD`.
- Source list variable `LIBCODY_SOURCES`.
- Metadata variables: `PACKAGE_NAME`, `LIBCODY_VERSION_*`, `PACKAGE_VERSION`, `CODY_REVISION`.

## Control Flow
1. Rejects in-source builds and sets a default build type when none is chosen.
2. Establishes `cmake` module search paths and determines whether the build is standalone or integrated.
3. In standalone mode, computes package/version metadata and attempts to derive a git revision plus “modified” suffix.
4. Includes `libcody-config-ix.cmake` to append compiler flags and policy settings.
5. Builds either static library `cody` or LLVM component `LLVMcody`, then installs headers/library in standalone mode.

## Dependencies
- Depends on CMake 3.4.3+ and helper module `cmake/libcody-config-ix.cmake`.
- Uses git when available for revision stamping.
- Source list references additional libcody implementation files beyond this work item.

## Integration Points
- Controls how `buffer.cc`, `client.cc`, and `cody.hh` are compiled.
- In in-tree mode, integrates with LLVM’s `add_llvm_component_library`.
- Defines compile-time macros like `PACKAGE_URL`, `PACKAGE_VERSION`, and `NMS_CHECKING` that implementation files can consume.

## Risks
- Build behavior differs between standalone and in-tree modes, so configuration bugs can be mode-specific.
- Git revision detection is best-effort and can silently degrade to `"unknown"` or include a modified suffix.
- The source list is manual; newly added implementation files must be mirrored here.

## Test/Build Signals
- Strong build signal: this is the primary CMake entrypoint for libcody.
- `message(STATUS ...)` lines provide visible configuration diagnostics during generation.
- Successful standalone install requires correct target properties and header path setup here.
