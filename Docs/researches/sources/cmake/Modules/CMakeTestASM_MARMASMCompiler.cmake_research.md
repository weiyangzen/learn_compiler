# Research: sources/cmake/Modules/CMakeTestASM_MARMASMCompiler.cmake

## Purpose
- Selects the `_MARMASM` dialect and reuses the generic assembler-compiler probe for Microsoft ARM assembler variants.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `_MARMASM`, includes `CMakeTestASMCompiler`, then unsets the dialect marker.

## Control Flow
- Straight-line wrapper with no extra validation beyond what the shared helper performs.

## Dependencies
- Depends on `CMakeTestASMCompiler.cmake` and assembler discovery for the `ASM_MARMASM` language.

## Integration Points
- Participates in `enable_language(ASM_MARMASM)` flows.

## Risks
- Like the generic helper, it can only confirm compiler presence, not real assembly success on target code.

## Test/Build Signals
- Produces `CMAKE_ASM_MARMASM_COMPILER_WORKS` via the shared helper’s cache write.
