# Research: sources/cmake/Modules/CMakeTestASM_POASMCompiler.cmake

## Purpose
- Routes `ASM_POASM` compiler checking through the generic assembler test using the `_POASM` dialect suffix.

## Important APIs/Data Structures
- Temporarily sets `ASM_DIALECT="_POASM"` before including `CMakeTestASMCompiler`.

## Control Flow
- Contains no custom branches; success criteria are inherited from the generic assembler helper.

## Dependencies
- Depends on `CMakeTestASMCompiler.cmake` and prior POASM compiler discovery.

## Integration Points
- Used during enablement of the `ASM_POASM` language.

## Risks
- As with the other assembler wrappers, a discovered executable is treated as “works” without a real assembly probe.

## Test/Build Signals
- The resulting status is `CMAKE_ASM_POASM_COMPILER_WORKS`.
