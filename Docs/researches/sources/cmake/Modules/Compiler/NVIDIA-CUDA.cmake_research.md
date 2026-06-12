# Research: sources/cmake/Modules/Compiler/NVIDIA-CUDA.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/NVIDIA`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_CUDA_COMPILER_HAS_DEVICE_LINK_PHASE`, `_CMAKE_CUDA_WHOLE_FLAG`, `_CMAKE_CUDA_RDC_FLAG`, `_CMAKE_CUDA_PTX_FLAG`, `_CMAKE_CUDA_CUBIN_FLAG`, `_CMAKE_CUDA_FATBIN_FLAG`, `_CMAKE_CUDA_OPTIX_FLAG`, `CMAKE_CUDA_DEVICE_LINK_OPTIONS_IPO`, `CMAKE_CUDA_DEVICE_COMPILER_WRAPPER_FLAG`, `CMAKE_CUDA_DEVICE_COMPILER_WRAPPER_FLAG_SEP`, `CMAKE_CUDA_DEVICE_LINKER_WRAPPER_FLAG`, `CMAKE_CUDA_DEVICE_LINKER_WRAPPER_FLAG_SEP`.
- Notable helper invocations include `__compiler_nvidia_cxx_standards(CUDA)`, `__compiler_nvidia_cuda_flags(CUDA)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `CMAKE_CUDA_COMPILER_VERSION VERSION_GREATER_EQUAL "11.7.0"`, `CMAKE_CUDA_COMPILER_VERSION VERSION_GREATER_EQUAL 11.2`.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/NVIDIA`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
