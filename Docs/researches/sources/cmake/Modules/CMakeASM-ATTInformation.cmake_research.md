# Research: sources/cmake/Modules/CMakeASM-ATTInformation.cmake

## Purpose
This module specializes generic ASM language support for AT&T syntax assemblers, primarily GNU `as`-style toolchains. It selects the dialect tag, narrows source extensions, and overrides the compile rule before delegating to the common ASM information module.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `-ATT`.
- Defines `CMAKE_ASM-ATT_SOURCE_FILE_EXTENSIONS` as `s;asm`, intentionally excluding `.S` because those files are expected to be preprocessed by a C compiler.
- Defines `CMAKE_ASM-ATT_COMPILE_OBJECT`.
- Includes `CMakeASMInformation` for the rest of the rule initialization.

## Control Flow
- The file is linear: set dialect, set per-dialect variables, include generic ASM info, clear `ASM_DIALECT`.
- No branching beyond comments explaining why `.S` is omitted.

## Dependencies
- Depends directly on `CMakeASMInformation.cmake`.

## Integration Points
- Used after `CMakeDetermineASM-ATTCompiler.cmake` selects the assembler.
- Feeds generator rule variables consumed later by language enablement and target generation.

## Risks
- Correct behavior depends on callers respecting the distinction between preprocessed `.S` and raw assembler source.
- The unusual `-ATT` suffix becomes part of variable names, so downstream code must use the same naming convention exactly.

## Test/Build Signals
- No explicit tests.
- Build signal is successful generation of ASM compile commands for GNU `as`-style toolchains without trying to preprocess raw assembler unexpectedly.
