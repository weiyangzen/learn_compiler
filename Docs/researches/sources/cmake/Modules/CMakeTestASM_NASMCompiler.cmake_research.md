# Research: sources/cmake/Modules/CMakeTestASM_NASMCompiler.cmake

## Purpose
- Specializes the generic assembler check for NASM by selecting the `_NASM` dialect namespace.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `_NASM` during inclusion of `CMakeTestASMCompiler`.

## Control Flow
- Thin wrapper only; all substantive logic lives in the shared assembler probe.

## Dependencies
- Depends on `CMakeTestASMCompiler.cmake` and NASM compiler discovery.

## Integration Points
- Used by internal language enablement for `ASM_NASM`.

## Risks
- No syntax or code-generation validation is performed.

## Test/Build Signals
- Emits `CMAKE_ASM_NASM_COMPILER_WORKS` through the shared helper.
