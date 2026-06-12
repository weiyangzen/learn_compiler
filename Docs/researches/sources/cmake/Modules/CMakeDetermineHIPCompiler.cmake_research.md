# Research: sources/cmake/Modules/CMakeDetermineHIPCompiler.cmake

## Purpose
This module enables HIP by selecting a supported compiler, classifying the HIP platform (`amd`, `nvidia`, or `spirv`), finding ROCm or CUDA runtime assets, determining default architectures, and persisting the resulting toolchain state. It is more than compiler discovery; it also bootstraps enough runtime knowledge for later HIP package resolution.

## Important APIs/data structures
The file is executed for side effects and mainly manipulates `CMAKE_HIP_PLATFORM`, `CMAKE_HIP_COMPILER`, `CMAKE_HIP_COMPILER_ID`, `CMAKE_HIP_COMPILER_ROCM_ROOT`, `CMAKE_HIP_COMPILER_ROCM_LIB`, `CMAKE_HIP_ARCHITECTURES`, implicit host-link variables, CUDA toolkit metadata, and `_CMAKE_TOOLCHAIN_LOCATION`. It also uses vendor regex tables and writes `CMakeHIPCompiler.cmake`.

## Control flow
It first rejects unsupported generators, then infers or validates the HIP platform using `hipconfig --platform`. Compiler selection comes from `HIPCXX`, platform-specific defaults (`nvcc` for NVIDIA, `clang++` plus `hipconfig --hipclangpath` for AMD/spirv), and explicit rejection of the `hipcc` wrapper. After an initial vendor probe it takes diverging paths: NVIDIA loads CUDA toolkit metadata and optional host compiler state, while Clang/spirv may inject chipStar-specific identification flags. It then performs full compiler id detection, finds ROCm roots through compiler output, `hipconfig`, or `HIP_PATH`, parses implicit link information early to infer library architecture, locates the `hip-lang` package directory, resolves binutils, computes default architectures from CUDA metadata or `rocm_agent_enumerator`, and finally writes the compiler snapshot.

## Dependencies
Key dependencies are `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeParseImplicitLinkInfo.cmake`, `CMakeParseLibraryArchitecture.cmake`, `CMakeFindBinUtils`, and several internal modules such as `Internal/CMakeCUDAFindToolkit`, `Internal/CMakeCUDAArchitecturesValidate`, `Internal/CMakeCUDAArchitecturesAll`, `Internal/CMakeNVCCParseImplicitInfo`, `Internal/CMakeCUDAFilterImplicitLibs`, and `Internal/CMakeChipStarHIP`. External tools include `hipconfig`, the chosen compiler, and optionally `rocm_agent_enumerator`.

## Integration points
The module seeds later `CMakeHIPInformation.cmake` loading, `find_package(hip-lang)` resolution, default architecture handling for targets, and HIP runtime library selection. Its configured output file is also reused by `try_compile` and later configure passes so HIP enablement does not need to redo full discovery.

## Risks
HIP support here is heavily dependent on external tool output contracts and filesystem layout assumptions under ROCm or CUDA installations. Small changes in `hipconfig`, compiler banners, or package directory layout can break discovery paths, and the multiple platform-specific fallbacks increase the chance of partially consistent state where the compiler is known but runtime package lookup fails.

## Test/build signals
Success is indicated by populated `CMAKE_HIP_COMPILER_ID`, a valid `CMAKE_HIP_PLATFORM`, a resolved ROCm or CUDA runtime root, and a configured `CMakeHIPCompiler.cmake`. Common failure signals are fatal errors about `hipcc` wrappers, unsupported platform values, missing HIP root directories, absent `hip-lang-config.cmake`, or inability to determine a default HIP architecture.
