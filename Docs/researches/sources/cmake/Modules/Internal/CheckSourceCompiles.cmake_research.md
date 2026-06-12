# Research: sources/cmake/Modules/Internal/CheckSourceCompiles.cmake

## Purpose
Provides the internal try_compile-backed primitive used to answer “can this source compile and link under the current toolchain settings?” queries.

## Important APIs/Data Structures
Defined entry points: function `CMAKE_CHECK_SOURCE_COMPILES`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. The critical path performs a `try_compile` probe and then post-processes the result/output into cached test state. Validation failures stop configuration early with explicit diagnostics when prerequisites or inferred layouts are invalid. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
External/runtime dependencies: `enabled CMake language toolchains`.

## Integration Points
It integrates into higher-level `Check*` or compiler-detection modules rather than being a public project-facing API.

## Risks
Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Results are cached internally, which can preserve stale detection state across re-configures unless users clear the build tree or cache entries.

## Test/Build Signals
Contains `try_compile`, so configure-time probe success/failure and captured output are the primary validation signals. Emits explicit CMake check messages, which show up in configure logs as direct success/failure indicators.
