# Research: sources/cmake/Modules/CMakeASM_POASMInformation.cmake

## Purpose
This small wrapper registers the `_POASM` assembler dialect, sets its source extension, and reuses the generic ASM information initializer.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `_POASM`.
- Defines `CMAKE_ASM_POASM_SOURCE_FILE_EXTENSIONS` as `asm`.
- Includes `CMakeASMInformation`.

## Control Flow
- Straight-line wrapper: define dialect, include shared logic, clear dialect.

## Dependencies
- Direct dependency on `CMakeASMInformation.cmake`.

## Integration Points
- Intended to pair with `CMakeDetermineASM_POASMCompiler.cmake`, which seeds the compiler name as `poasm`.
- Allows the POASM dialect to participate in normal language-enable flows without duplicating the generic rule setup.

## Risks
- The file does almost no validation, so all behavior depends on generic ASM support and any external compiler/platform modules for POASM.
- Missing compiler-specific modules would push the dialect onto generic fallbacks.

## Test/Build Signals
- No explicit tests.
- Success signal is that enabling `ASM_POASM` results in populated rule variables and usable compile commands.
