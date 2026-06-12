# Research: sources/cmake/Modules/CMakeCUDAInformation.cmake

## Purpose
`CMakeCUDAInformation.cmake` defines the build-rule model for CUDA after compiler detection has already discovered toolkit paths, host link behavior, implicit libraries, and architecture defaults. It wires those results into compile, host-link, and device-link command templates.

## Important APIs/Data Structures
- Sets `CMAKE_CUDA_OUTPUT_EXTENSION` and `CMAKE_INCLUDE_FLAG_CUDA`.
- Builds `__IMPLICIT_LINKS` from `CMAKE_CUDA_HOST_IMPLICIT_LINK_DIRECTORIES` and `_LIBRARIES`.
- Loads optional `Compiler/<id>-CUDA` and platform CUDA modules.
- Initializes `CMAKE_CUDA_FLAGS`, `CMAKE_CUDA_STANDARD_LIBRARIES`, launcher variables, and rule templates:
  - `CMAKE_CUDA_COMPILE_OBJECT`
  - `CMAKE_CUDA_LINK_EXECUTABLE`
  - `CMAKE_CUDA_DEVICE_LINK_LIBRARY`
  - `CMAKE_CUDA_DEVICE_LINK_EXECUTABLE`
  - `CMAKE_CUDA_DEVICE_LINK_COMPILE`

## Control Flow
- Chooses platform object extension.
- Imports compiler/platform modules before user overrides so both can influence `_INIT` values.
- Adds host implicit link flags to shared-library and executable link command templates.
- Computes separate device-link search flags from CUDA-only implicit directories containing static device libraries.

## Dependencies
- Depends on variables prepared by `CMakeDetermineCUDACompiler.cmake`.
- Includes `CMakeCommonLanguageInclude.cmake`.
- Uses toolkit path variables such as `CMAKE_CUDA_COMPILER_TOOLKIT_LIBRARY_ROOT`.

## Integration Points
- Supports both host compilation and separable compilation/device-link flows.
- The generated rules are consumed by generators when handling CUDA object compilation, host link, and device-link helper steps.

## Risks
- The module assumes earlier compiler detection populated a large variable surface correctly; bad implicit link parsing propagates directly into generated commands.
- Device-link stub compilation is toolkit-layout-sensitive.
- Host-link behavior differs materially between NVCC and Clang CUDA paths, so missing compiler-specific modules can be painful.

## Test/Build Signals
- No explicit tests here.
- Practical signals are successful CUDA target generation, correct host links, and working separable compilation/device linking.
