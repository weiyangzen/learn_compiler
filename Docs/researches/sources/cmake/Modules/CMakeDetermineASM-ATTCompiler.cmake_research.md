# Research: sources/cmake/Modules/CMakeDetermineASM-ATTCompiler.cmake

## Purpose
This wrapper seeds compiler candidates for the AT&T-syntax assembler dialect and then delegates the real discovery work to the generic ASM compiler-detection module.

## Important APIs/Data Structures
- Sets `ASM_DIALECT` to `-ATT`.
- Seeds `CMAKE_ASM-ATT_COMPILER_LIST` with `${_CMAKE_TOOLCHAIN_PREFIX}gas` and `${_CMAKE_TOOLCHAIN_PREFIX}as`.
- Includes `CMakeDetermineASMCompiler`.

## Control Flow
- Straight-line wrapper: define dialect and candidate list, invoke shared detection, clear dialect.

## Dependencies
- Depends on `CMakeDetermineASMCompiler.cmake`.

## Integration Points
- Pairs with `CMakeASM-ATTInformation.cmake`.
- Uses `_CMAKE_TOOLCHAIN_PREFIX` if earlier language detection already discovered a cross-toolchain prefix.

## Risks
- If the toolchain prefix is wrong or unset in a cross environment, the candidate list may miss the real assembler.
- All richer detection behavior depends on the shared ASM determine module.

## Test/Build Signals
- No explicit tests.
- Signal is successful detection of a GNU-style AT&T assembler and generation of cached compiler info.
