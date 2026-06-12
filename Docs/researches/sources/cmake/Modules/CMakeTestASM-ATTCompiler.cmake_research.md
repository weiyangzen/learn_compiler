# Research: sources/cmake/Modules/CMakeTestASM-ATTCompiler.cmake

## Purpose
- Adapts the generic assembler-compiler probe to the `ASM-ATT` dialect by selecting the appropriate dialect suffix.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `-ATT`, includes `CMakeTestASMCompiler`, then clears `ASM_DIALECT`.

## Control Flow
- The module is a thin wrapper. All meaningful detection is delegated to `CMakeTestASMCompiler`.

## Dependencies
- Depends directly on `CMakeTestASMCompiler.cmake` and the convention that dialect-specific assembler variables are named `CMAKE_ASM<dialect>_*`.

## Integration Points
- Used during `enable_language(ASM-ATT)` or equivalent internal language setup for GNU-style AT&T assembler syntax.

## Risks
- Because no try-compile occurs here, success only means the compiler variable exists and, for plain `ASM`, that an ID was detected.

## Test/Build Signals
- The resulting signal is `CMAKE_ASM-ATT_COMPILER_WORKS` as set by the included generic helper.
