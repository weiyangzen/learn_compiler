# Research: sources/ccache/src/third_party/CMakeLists.txt
## Purpose
This CMake file is the entry point for vendored third-party dependencies under `sources/ccache/src/third_party`.

## Important APIs/Data Structures
Its main “API” is a set of `add_subdirectory` and `if(NOT TARGET ...)` guards for `blake3`, `cpp-httplib`, `fmt`, and `tl-expected`, plus unconditional inclusion of `cxxurl` and `win32-compat`.

## Control Flow
Build control flow is target-presence driven: bundled dependencies are only added if a target with the expected dependency name does not already exist. `cpp-httplib` is additionally gated by `HTTP_STORAGE_BACKEND`.

## Dependencies
This file depends on the surrounding CMake project defining target names such as `dep_blake3`, `dep_fmt`, and `dep_tlexpected`, and optionally `HTTP_STORAGE_BACKEND`.

## Integration Points
It is the central switchboard that wires ccache’s build to its vendored libraries. The util modules in this work item rely directly on `fmt`, `tl-expected`, BLAKE3, xxhash dispatch libraries, and zstd linkage configured elsewhere.

## Risks
Conditional inclusion based on target existence can hide configuration mistakes if external targets do not actually match the expected API. Dependency graph changes here affect many translation units indirectly.

## Test/Build Signals
The build graph itself is the signal: successful configuration should materialize the expected dependency targets exactly once, with `cpp-httplib` only when HTTP storage is enabled.
