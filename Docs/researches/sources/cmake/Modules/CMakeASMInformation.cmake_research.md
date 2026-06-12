# Research: sources/cmake/Modules/CMakeASMInformation.cmake

## Purpose
`CMakeASMInformation.cmake` is the generic rule initializer for assembler languages and dialects. It fills in output extensions, include flag syntax, compiler/platform includes, cache initialization, and default compile/archive/link rule templates.

## Important APIs/Data Structures
- Uses `ASM_DIALECT` as a parameterized suffix to populate variables like `CMAKE_ASM${ASM_DIALECT}_COMPILE_OBJECT`.
- Loads compiler-specific modules `Compiler/<id>-ASM<dialect>` and platform modules `Platform/<system>-<compiler>-ASM<dialect>[-<processor>]`.
- Initializes `CMAKE_ASM${ASM_DIALECT}_FLAGS` and rule variables for compile, archive, and link steps.
- Sets linker/runtime flag aliases and `CMAKE_ASM${ASM_DIALECT}_INFORMATION_LOADED`.

## Control Flow
- Chooses `.o` vs `.obj` by host platform.
- Normalizes the compiler basename, with `as` remapped to `gas`.
- Tries compiler-specific include first, then falls back to generic platform files, then processor-specific files.
- Applies user override files before caching flag defaults.
- Fills any undefined rule templates with generic assembler commands.

## Dependencies
- Reads optional compiler and platform modules under `Compiler/` and `Platform/`.
- Uses `cmake_initialize_per_config_variable` from the broader CMake language runtime.

## Integration Points
- Shared by dialect-specific modules such as `ASM`, `ASM-ATT`, `ASM_NASM`, `ASM_MASM`, and others.
- The produced variables are consumed by generators and by downstream linker-information logic.

## Risks
- Behavior is highly convention-driven; wrong `ASM_DIALECT` setup in callers would redirect all variable names.
- Fallback to generic platform files can hide missing compiler-specific support until later build stages.
- Runtime/link flag inheritance assumes C-like platform semantics unless overridden elsewhere.

## Test/Build Signals
- Emits a warning for generic `ASM` if no compiler-specific file is found.
- Success is mostly structural: populated rule variables and successful assembler target generation for enabled ASM languages.
