# Research: sources/cmake/Modules/CMakeParseLibraryArchitecture.cmake

## Purpose
- Infers a library-architecture directory name, such as a multiarch suffix, from implicit library directories and objects discovered during compiler probing.

## Important APIs/Data Structures
- Exposes one function: `cmake_parse_library_architecture(lang implicit_dirs implicit_objs output_var)`.
- Primary inputs are the `implicit_dirs` and `implicit_objs` lists plus `CMAKE_LIBRARY_ARCHITECTURE_REGEX`, `CMAKE_CXX_COMPILER_ID`, `CMAKE_SYSROOT`, and QNX/QCC-specific path assumptions.

## Control Flow
- The function first searches implicit directories for `/lib/<regex>` endings and records the final path component when matched.
- If directories do not reveal the architecture, it falls back to parent directories of implicit object files and checks for `/usr/lib/<regex>` or `/lib/<regex>`.
- A separate QCC-specific branch looks for `.../<arch>/lib` directly under `CMAKE_SYSROOT`, then exports the detected value to the caller’s parent scope.

## Dependencies
- Depends on prior implicit-link discovery and on a populated `CMAKE_LIBRARY_ARCHITECTURE_REGEX`.

## Integration Points
- Used as a follow-on refinement step after compiler/linker probing to set architecture-sensitive search metadata in a toolchain.

## Risks
- Detection quality depends entirely on the path patterns present in implicit dirs/objects; stripped or unusual toolchains may yield no architecture.
- The QCC branch is highly layout-specific and assumes a sysroot organization that may not hold for custom SDKs.

## Test/Build Signals
- The only positive signal is `output_var` being set in the parent scope.
- No fatal diagnostics are emitted; absence of an output value means later consumers must tolerate missing architecture metadata.
