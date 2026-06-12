# Research: sources/cmake/Modules/CMakeASM_NASMInformation.cmake

## Purpose
`CMakeASM_NASMInformation.cmake` configures NASM/YASM support, including object-format selection for Windows, Apple, and ELF targets, compiler-driven dependency file behavior, and NASM-specific compile/link rules.

## Important APIs/Data Structures
- Defines `CMAKE_ASM_NASM_SOURCE_FILE_EXTENSIONS` as `nasm;asm`.
- Computes `CMAKE_ASM_NASM_OBJECT_FORMAT` from platform, pointer size, and architecture-id variables, producing values like `win64`, `macho64`, `elfx32`, or `elf32`.
- Defines compile and link rule templates for NASM.
- When compiler id is `NASM`, sets depfile flags and Makefile/WMake dependency mode variables.
- Includes generic `CMakeASMInformation`.

## Control Flow
- Chooses object format through nested platform and architecture tests, preferring detected pointer size and compiler architecture ids over raw processor strings.
- Fills rule defaults only if toolchain/platform files have not already done so.
- Enables compiler-generated dependency extraction only for matching generators.

## Dependencies
- Depends on `CMakeASMInformation.cmake`.
- Uses architecture signals from C/CXX ABI detection when available.

## Integration Points
- Works with both `nasm` and `yasm`, paired with `CMakeDetermineASM_NASMCompiler.cmake`.
- Feeds depfile support into Makefile-style generators.

## Risks
- Object-format inference is heuristic when pointer-size variables are not known yet.
- `elfx32` detection depends on x86_64 architecture ids being available; incomplete earlier probes can shift output format.
- Link rule uses `CMAKE_LINKER` directly rather than a compiler driver, which can expose platform differences quickly.

## Test/Build Signals
- No self-tests.
- Build signal is successful assembly plus dependency tracking, especially for Makefile/WMake generators where depfile support is toggled on.
