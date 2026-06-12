# Research: sources/cmake/Modules/CMakeDetermineASM_MASMCompiler.cmake

## Purpose
This wrapper chooses between `ml` and `ml64` for Microsoft MASM based on the Visual Studio or detected target architecture, then hands off to the generic ASM compiler-detection path.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `_MASM`.
- Chooses `CMAKE_ASM_MASM_COMPILER_INIT` as `ml64` for Win64/Itanium/x64/IA64 contexts, otherwise `ml`.
- Includes `CMakeDetermineASMCompiler`.

## Control Flow
- Single architecture-based conditional using `CMAKE_VS_PLATFORM_NAME`, `MSVC_C_ARCHITECTURE_ID`, and `MSVC_CXX_ARCHITECTURE_ID`.

## Dependencies
- Depends on `CMakeDetermineASMCompiler.cmake`.

## Integration Points
- Pairs with `CMakeASM_MASMInformation.cmake`.
- Uses architecture information established during C/CXX compiler detection when available.

## Risks
- Hardcoded architecture-name matching may lag newer VS platform identifiers.
- Wrong upstream architecture detection propagates directly into wrong assembler selection.

## Test/Build Signals
- No standalone tests.
- Success is detection of the expected MASM frontend and creation of the cached ASM compiler file.
