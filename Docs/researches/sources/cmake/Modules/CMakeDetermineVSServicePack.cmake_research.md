# Research: sources/cmake/Modules/CMakeDetermineVSServicePack.cmake

## Purpose
This deprecated module maps legacy MSVC compiler versions to pre-Visual Studio 2013 service-pack identifiers such as `vc90sp1` or `vc110sp4`. It exists as a compatibility layer for older projects that still request service-pack classification explicitly.

## Important APIs/data structures
Its public API is `DetermineVSServicePack(<var>)`. Internal helpers are `_DetermineVSServicePackFromCompiler`, `_DetermineVSServicePack_FastCheckVersionWithCompiler`, `_DetermineVSServicePack_CheckVersionWithTryCompile`, and `_DetermineVSServicePack_CheckVersionWithTryRun`. The central data structure is the hard-coded mapping from `_MSC_FULL_VER`-style version strings to service-pack labels.

## Control flow
At load time the file checks policy `CMP0196`, bails out if the module is forbidden, and emits a deprecation warning for modern minimum-required versions. `DetermineVSServicePack` then tries three increasingly expensive strategies: parse `cl -?` output, inspect compiler version strings produced during `try_compile`, and finally `try_run` a tiny program that prints `_MSC_FULL_VER`. When a version string is obtained, the mapping helper converts it to one of the legacy `vcXX`/`vcXXspY` identifiers and stores it in an internal cache variable.

## Dependencies
The module depends on policy state, an available MSVC-like `CMAKE_CXX_COMPILER`, `try_compile`, `try_run`, and writable `CMAKE_BINARY_DIR` scratch files. It also depends on `MSVC_VERSION` to sanity-check the fast `cl -?` path.

## Integration points
Older project logic can include this module and gate code paths on the resulting service-pack string, but modern CMake code should instead use `CMAKE_<LANG>_COMPILER_VERSION`. Its compatibility role is mostly confined to legacy Windows build scripts.

## Risks
The module is effectively frozen and only knows a small set of pre-2013 MSVC versions, so any newer toolchain yields an empty result even if detection succeeded. It also uses `try_run`, which is fragile or unavailable in many cross-compiling scenarios, making the slowest fallback path unreliable in precisely the environments where compiler probing is already difficult.

## Test/build signals
Success yields a cached variable like `vc100sp1` or `vc110sp4`; no result means either the compiler version was unknown or all probing strategies failed. Additional signals are the deprecation warning on include, a fatal policy error under `CMP0196 NEW`, and temporary scratch files in `CMAKE_BINARY_DIR` during `try_compile`/`try_run`.
