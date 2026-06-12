# Research: sources/cmake/Modules/CMakeTestASMCompiler.cmake

## Purpose
- Implements the generic “does this assembler language exist well enough to proceed” check used by several assembler dialect wrappers.

## Important APIs/Data Structures
- Uses `_ASM_COMPILER_WORKS` as a transient result and writes `CMAKE_ASM${ASM_DIALECT}_COMPILER_WORKS` to the cache.
- Reads `CMAKE_ASM${ASM_DIALECT}_COMPILER` and, for plain `ASM`, `CMAKE_ASM${ASM_DIALECT}_COMPILER_ID`.

## Control Flow
- Initializes failure, flips success on when a compiler executable variable is present, and adds one more guard for the undifferentiated `ASM` language: if compiler ID detection failed, the result is forced back to false.
- Stores the final result as an internal cache entry.

## Dependencies
- Depends on dialect wrappers to set `ASM_DIALECT` and on earlier compiler-discovery code to populate assembler variables.

## Integration Points
- Included by dialect-specific wrappers such as `ASM-ATT`, `ASM_MASM`, `ASM_NASM`, and others.

## Risks
- This probe does not verify that the assembler can compile code for the active architecture. It only checks discovery metadata.

## Test/Build Signals
- The main signal is the cached `CMAKE_ASM${ASM_DIALECT}_COMPILER_WORKS` value.
