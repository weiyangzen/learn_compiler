# Research: sources/cmake/Modules/CMakeCompilerCUDAArch.h

## Purpose
This helper source fragment probes the installed CUDA runtime for available device architectures and prints them as semicolon-separated major/minor pairs so CMake can infer default CUDA architectures from actual hardware.

## Important APIs/Data Structures
- Includes `<cstdio>` and `<cuda_runtime.h>`.
- Defines `cmakeCompilerCUDAArch()`, which queries `cudaGetDeviceCount` and `cudaGetDeviceProperties`.
- Emits architecture identifiers with `std::printf("%s%d%d", sep, prop.major, prop.minor)`.

## Control Flow
- If no devices are found or the runtime query fails, it writes an error to `stderr` and returns false-ish.
- Otherwise it iterates devices, prints each architecture code, and tracks whether any usable result was found.
- Emits a second error if enumeration succeeded but no architecture string was produced.

## Dependencies
- Requires the CUDA runtime headers and runtime APIs.
- Used by CUDA compiler-detection and architecture-default logic.

## Integration Points
- Supports the higher-level `CMakeDetermineCUDACompiler.cmake` path when default architecture detection is needed.
- Couples configuration logic to the presence of accessible CUDA devices.

## Risks
- Hardware-dependent detection can fail on headless systems, CI, or restricted containers even if the toolkit is installed.
- The return type is `bool` but the no-device branch returns `-1`, relying on C++ truthiness semantics rather than strict boolean style.

## Test/Build Signals
- Printed architecture list is the positive signal.
- Error messages “No CUDA devices found.” or “No CUDA architecture detected from any devices.” are the negative signals.
