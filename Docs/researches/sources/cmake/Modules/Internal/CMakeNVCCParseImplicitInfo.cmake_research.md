# Research: sources/cmake/Modules/Internal/CMakeNVCCParseImplicitInfo.cmake

## Purpose
This macro parses verbose `nvcc` compiler-id output to recover the host link launcher, implicit host link libraries/directories, default CUDA runtime linkage, default architectures, and toolkit include directories.

## Important APIs/Data Structures
- Entry point: `cmake_nvcc_parse_implicit_info(lang lang_var_)`.
- Key inputs: `CMAKE_<lang>_COMPILER_PRODUCED_OUTPUT`, `CMAKE_<lang>_SIMULATE_ID`, `CMAKE_LINKER`, `CMAKE_<lang>_IMPLICIT_OBJECT_REGEX`.
- Key outputs: `CMAKE_<lang>_HOST_LINK_LAUNCHER`, `CMAKE_<lang>_HOST_IMPLICIT_LINK_LIBRARIES`, `_DIRECTORIES`, `_FRAMEWORK_DIRECTORIES`, `CMAKE_<lang>_RUNTIME_LIBRARY_DEFAULT`, `CMAKE_<lang>_ARCHITECTURES_DEFAULT`, `${lang_var_}TOOLKIT_INCLUDE_DIRECTORIES`.
- Uses `CMAKE_PARSE_IMPLICIT_LINK_INFO` on a synthesized `cuda-fake-ld` command line.

## Control Flow
The macro first normalizes the compiler output, then extracts the last seen `PATH=`, `LIBRARIES=`, `INCLUDES=`, and `SYSTEM_INCLUDES=` assignments plus any `-arch compute_XX` tokens. It scans the verbose output lines to find the host link line, with special handling for `link.exe` and response-resource files on Windows. Once a link line is found, it resolves the host link launcher, prepends `cuda-fake-ld`, and delegates parsing of implicit link data to `CMAKE_PARSE_IMPLICIT_LINK_INFO`. It then infers the default CUDA runtime mode from whether `cudart_static` or `cudart` appears, parses include and system-include arguments into absolute toolkit include directories, and logs detailed configure diagnostics. If it cannot extract a host link line, it fails fatally.

## Dependencies
- Depends on NVCC verbose output format and on helper `CMAKE_PARSE_IMPLICIT_LINK_INFO`.
- Uses `find_program`, `file(READ)`, `separate_arguments`, and the platform info directory for response-file expansion.

## Integration Points
- Central to CUDA compiler detection for host-link behavior and default runtime inference.
- Feeds later filtering helpers that remove toolkit includes and selected runtime libraries from implicit sets.

## Risks
- Highly regex- and format-dependent; any nvcc output change can break extraction.
- Windows response-file handling relies on a specific temporary file naming pattern.
- Because it mutates many caller-visible variables in macro scope, partial parsing can leave intermediate state behind when later steps fail.

## Test/Build Signals
- Success yields populated host implicit link variables, runtime default, default architectures, and toolkit include directories.
- Failure logs `Failed to parse ... nvcc implicit link information` and raises `Failed to extract nvcc implicit link line.`
