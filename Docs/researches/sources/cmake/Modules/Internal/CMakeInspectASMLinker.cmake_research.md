# Research: sources/cmake/Modules/Internal/CMakeInspectASMLinker.cmake

## Purpose
This generic inspection module rewrites the stored compiler-information file for an ASM dialect so learned compiler/linker values survive reconfiguration.

## Important APIs/Data Structures
- Uses a `block()` to snapshot variables into `_CMAKE_ASM_<field>` temporary names.
- Captures compiler fields such as `COMPILER`, `COMPILER_ID`, `COMPILER_VERSION`, and linker fields such as `COMPILER_LINKER_ID`, `_VERSION`, `_FRONTEND_VARIANT`, `LINKER_DEPFILE_SUPPORTED`, `LINKER_PUSHPOP_STATE_SUPPORTED`.
- Generates `${CMAKE_PLATFORM_INFO_DIR}/CMakeASM${ASM_DIALECT}Compiler.cmake` from `${CMAKE_ROOT}/Modules/CMakeASMCompiler.cmake.in`.

## Control Flow
Inside a scoped `block()`, the module iterates a hard-coded list of compiler and linker metadata fields, copying `CMAKE_ASM<dialect>_<field>` values into template variables with `_CMAKE_ASM_` prefixes. It then runs `configure_file(... @ONLY)` to regenerate the persistent platform-info file.

## Dependencies
- Requires `ASM_DIALECT`, `CMAKE_ROOT`, and populated compiler/linker metadata variables.
- Depends on the `CMakeASMCompiler.cmake.in` template.

## Integration Points
- Part of the compiler/linker inspection phase that materializes detection results into reusable cache-side files.

## Risks
- The field list must stay in sync with `CMakeDetermineASMCompiler` and the template comments note that explicitly.
- Omitted fields will not persist across reruns.

## Test/Build Signals
- Successful execution writes `CMakeASM<dialect>Compiler.cmake` under `CMAKE_PLATFORM_INFO_DIR`.
