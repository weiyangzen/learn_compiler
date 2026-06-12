# Research: sources/cmake/Modules/CMakeDetermineASM_POASMCompiler.cmake

## Purpose
This minimal wrapper seeds `poasm` as the compiler candidate for the `_POASM` assembler dialect and hands off to the generic ASM compiler detector.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `_POASM`.
- Sets `CMAKE_ASM_POASM_COMPILER_INIT` to `poasm`.
- Includes `CMakeDetermineASMCompiler`.

## Control Flow
- Straight-line wrapper with no local branching.

## Dependencies
- Depends on `CMakeDetermineASMCompiler.cmake`.

## Integration Points
- Paired with `CMakeASM_POASMInformation.cmake`.
- Lets POASM reuse the generic ASM detection, binutils lookup, and cached reload flow.

## Risks
- Provides no extra hints or validation beyond the generic module.
- Assumes the compiler is discoverable as `poasm` in the active environment.

## Test/Build Signals
- No explicit tests.
- Signal is successful generic ASM detection using the seeded `poasm` executable name.
