# Research: sources/cmake/Modules/CMakeDetermineASM_MARMASMCompiler.cmake

## Purpose
This wrapper selects `armasm` or `armasm64` for the Microsoft ARM assembler dialect based on the Visual Studio platform/architecture context, then delegates to the shared ASM compiler-detection logic.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `_MARMASM`.
- Chooses `CMAKE_ASM_MARMASM_COMPILER_INIT` as `armasm64` for ARM64 contexts, otherwise `armasm`.
- Includes `CMakeDetermineASMCompiler`.

## Control Flow
- One conditional chooses the executable name from `CMAKE_VS_PLATFORM_NAME`, `CMAKE_C_COMPILER_ARCHITECTURE_ID`, and `CMAKE_CXX_COMPILER_ARCHITECTURE_ID`.
- The rest is delegated.

## Dependencies
- Depends on `CMakeDetermineASMCompiler.cmake`.
- Assumes surrounding Visual Studio/C/CXX detection has already populated architecture ids when available.

## Integration Points
- Pairs with `CMakeASM_MARMASMInformation.cmake`.
- Allows ARM MASM support to follow the same cached-compiler infrastructure as other ASM dialects.

## Risks
- Architecture selection is heuristic when upstream ids are absent.
- If Visual Studio naming conventions change, the chosen binary name may be wrong.

## Test/Build Signals
- No self-tests.
- Success signal is discovery and identification of the proper `armasm` executable for the active platform.
