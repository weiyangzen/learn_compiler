# Research: sources/cmake/Modules/Internal/CheckSourceRuns.cmake

## Purpose
Provides the internal try_run-backed primitive used to answer “can this source compile and execute?” queries, including cross-compiling handling.

## Important APIs/Data Structures
Defined entry points: function `CMAKE_CHECK_SOURCE_RUNS`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. The critical path performs a `try_run` probe, handling compile failures and cross-compiling cases separately from execution success. Validation failures stop configuration early with explicit diagnostics when prerequisites or inferred layouts are invalid. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
External/runtime dependencies: `enabled CMake language toolchains`.

## Integration Points
It integrates into higher-level `Check*` or compiler-detection modules rather than being a public project-facing API.

## Risks
Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Cross-compiling cannot always execute probes, so callers must be prepared for special non-boolean outcomes such as `FAILED_TO_RUN`. Results are cached internally, which can preserve stale detection state across re-configures unless users clear the build tree or cache entries.

## Test/Build Signals
Contains `try_run`, so validation depends on both compile success and runtime exit code, with special cross-compiling handling. Emits explicit CMake check messages, which show up in configure logs as direct success/failure indicators.
