# Research: sources/cmake/Modules/Internal/CMakeChipStarHIP.cmake

## Purpose
This file adapts CMake’s HIP support for the chipStar SPIR-V platform by overriding compile flags, link commands, and compiler-ID test flags when HIP uses Clang and the `spirv` platform.

## Important APIs/Data Structures
- Functions: `_cmake_chipstar_set_compiler_flags`, `_cmake_chipstar_set_link_commands`, `_cmake_chipstar_set_compiler_id_flags`.
- Key variables: `CMAKE_HIP_PLATFORM`, `CMAKE_HIP_COMPILER_ID`, `CMAKE_HIP_COMPILER_ROCM_ROOT`, `CMAKE_HIP_COMPILE_OBJECT`, `CMAKE_HIP_LINK_EXECUTABLE`, `CMAKE_HIP_CREATE_SHARED_LIBRARY`, `CMAKE_HIP_CREATE_SHARED_MODULE`, `CMAKE_HIP_COMPILER_ID_TEST_FLAGS_FIRST`.
- Uses `hipconfig --rocmpath` and environment `HIP_PATH` as discovery fallbacks.

## Control Flow
Each helper early-returns unless the platform is `spirv`; the compile-flags helper additionally requires Clang. The compile helper injects `--offload=spirv64`, `--hip-path`, header fixups, and disables default GPU/runtime wrappers. The link helper appends `libCHIP.so` to executable/shared-library/shared-module templates so CMake treats it as implicitly linked. The compiler-ID helper runs earlier in configuration, finds a ROCm path from `HIP_PATH` or `hipconfig`, and injects a single bundled flag string for compiler-ID probing.

## Dependencies
- Depends on HIP/ROCm layout under `CMAKE_HIP_COMPILER_ROCM_ROOT` or `HIP_PATH`.
- Calls external `hipconfig` when the environment variable is not enough.

## Integration Points
- Intended to be invoked from HIP compiler setup code before normal HIP rule generation.
- Alters low-level rule templates rather than target-level properties, so the effect is global for the configured HIP language.

## Risks
- The functions assume chipStar’s runtime layout and `spirv_fixups.h` path; any packaging/layout change breaks the injected commands.
- Link-template overrides are broad and can diverge from upstream HIP behavior if not kept in sync.

## Test/Build Signals
- Successful integration should produce HIP compile/link command lines containing `--offload=spirv64` and `libCHIP.so`.
- Compiler-ID detection on chipStar should succeed without linking `amdhip64`.
