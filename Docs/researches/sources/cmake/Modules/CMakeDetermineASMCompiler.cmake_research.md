# Research: sources/cmake/Modules/CMakeDetermineASMCompiler.cmake

## Purpose
This is the generic assembler compiler-discovery engine used by plain ASM and the various dialect-specific wrappers. It finds the assembler executable, identifies vendor/version/architecture details, derives toolchain prefix and sysroot information, locates associated binutils, and writes the cached compiler-info file used for later reloads.

## Important APIs/Data Structures
- Includes `CMakeDetermineCompiler.cmake`.
- Reads policy `CMP0194` to decide whether generic ASM detection may fall back to MSVC `cl`.
- Uses `CMAKE_ASM${ASM_DIALECT}_COMPILER[_INIT|_LIST|_ARG1]`.
- Defines vendor regex tables for GNU, AppleClang, Clang, ARMClang, MSVC, NASM, YASM, IAR, Renesas, and others.
- Includes `CMakeDetermineCompilerId` and later `CMakeFindBinUtils`.
- Persists results via `configure_file(... CMakeASM<dialect>Compiler.cmake)`.

## Control Flow
- If the compiler was not preset, it checks `ASM${ASM_DIALECT}` environment input and falls back to dialect-specific candidate lists.
- Generic `ASM` uses enabled C/CXX compilers as preferred candidates unless policy logic excludes MSVC-like frontends; otherwise it falls back to a broad default list.
- After locating the compiler, it runs vendor detection, performs special post-processing for IAR, Clang, and Renesas, infers sysroot, and reports the result.
- It then derives a toolchain prefix from assembler, C, or C++ naming patterns and configures the reload file.

## Dependencies
- Depends on `CMakeDetermineCompiler.cmake`, `CMakeDetermineCompilerId.cmake`, `CMakeFindBinUtils.cmake`, and optional `Compiler/<id>-FindBinUtils`.

## Integration Points
- Shared by `ASM`, `ASM-ATT`, `ASM_NASM`, `ASM_MASM`, `ASM_MARMASM`, and `ASM_POASM`.
- Produces cached variables later consumed by `CMakeASMInformation.cmake` and by `try_compile` reloads.

## Risks
- Detection logic is policy-sensitive and historically accumulated; generic ASM especially has tricky interactions with MSVC-like drivers.
- Vendor/version parsing is regex-based and can break on tool output changes.
- Toolchain prefix inference is heuristic and can misidentify exotic cross-toolchain naming schemes.

## Test/Build Signals
- Emits status lines for compiler identification and whether an assembler was found.
- Hard failures occur for invalid environment-specified compilers or missing required dialect initialization.
