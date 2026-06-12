# Research: sources/cmake/Modules/Internal/HeaderpadWorkaround.cmake

## Purpose
Apple-specific try_compile workaround that strips conflicting `-headerpad_max_install_names` linker flags when bitcode-related options are present.

## Important APIs/Data Structures
Defined entry points: function `__cmake_internal_workaround_headerpad_flag_conflict`. Notable invoked helpers: `break`, `__cmake_internal_workaround_headerpad_flag_conflict`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. The critical path performs a `try_compile` probe and then post-processes the result/output into cached test state. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
External/runtime dependencies: `enabled CMake language toolchains`.

## Integration Points
It integrates into higher-level `Check*` or compiler-detection modules rather than being a public project-facing API.

## Risks
Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Apple SDK, linker, and toolchain behavior changes can invalidate hard-coded flags, deployment-target rules, or workaround conditions.

## Test/Build Signals
Contains `try_compile`, so configure-time probe success/failure and captured output are the primary validation signals.
