# Research: sources/cmake/Modules/Internal/CMakeCUDAArchitecturesAll.cmake

## Purpose
This function computes the full set of CUDA GPU architectures that the current compiler/toolkit combination can target, plus the reduced “all-major” set, and exports both lists to the caller.

## Important APIs/Data Structures
- Entry point: `cmake_cuda_architectures_all(lang lang_var_)`.
- Inputs: `${lang_var_}TOOLKIT_VERSION`, `CMAKE_<lang>_COMPILER_ID`, `CMAKE_<lang>_COMPILER_VERSION`.
- Output variables: `CMAKE_<lang>_ARCHITECTURES_ALL`, `CMAKE_<lang>_ARCHITECTURES_ALL_MAJOR`.
- Internal lists are post-processed with `-real` suffixes except for the newest architecture, which keeps JIT generation enabled.

## Control Flow
The function bifurcates at CUDA 13, where the baseline supported architecture set changes completely. For older toolkits it starts from CUDA 7-era architectures, incrementally appends or removes entries as toolkit versions increase, and gates some newer architectures on whether the compiler is NVIDIA nvcc or a new-enough Clang. After building the lists, it strips the last entry from each list, appends `-real` to all remaining entries, and then re-adds the newest architecture unsuffixed so only the latest architecture produces JIT code.

## Dependencies
- Requires toolkit version discovery and compiler ID/version discovery to have run earlier.
- Encodes CUDA compatibility policy directly in the file rather than querying the toolkit dynamically.

## Integration Points
- Feeds higher-level CUDA architecture resolution for `all` and `all-major` user values.
- Works with the native and validation helpers in the same directory.

## Risks
- The architecture tables are version-sensitive and will require maintenance when NVIDIA adds or removes supported SM targets.
- The file intentionally hard-codes compiler/version gates for Clang; stale gates can under- or over-advertise supported architectures.

## Test/Build Signals
- Successful execution populates `CMAKE_<lang>_ARCHITECTURES_ALL` and `_ALL_MAJOR` in the parent scope.
- Regression signals would be incorrect architecture lists for a known toolkit/compiler combination.
