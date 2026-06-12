# Research: sources/cmake/Modules/CMakeTestASM_MASMCompiler.cmake

## Purpose
- Wraps the generic assembler probe for MASM-family assemblers by selecting the `_MASM` dialect suffix.

## Important APIs/Data Structures
- Uses `ASM_DIALECT="_MASM"` while including `CMakeTestASMCompiler`.

## Control Flow
- Delegates all actual detection to the generic assembler test helper.

## Dependencies
- Depends on `CMakeTestASMCompiler.cmake` and pre-populated `CMAKE_ASM_MASM_*` variables.

## Integration Points
- Used when enabling the `ASM_MASM` language.

## Risks
- Presence-based success can overstate actual toolchain viability if the assembler exists but cannot assemble the intended target syntax.

## Test/Build Signals
- The effective signal is the cache entry `CMAKE_ASM_MASM_COMPILER_WORKS`.
