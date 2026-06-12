# Research: sources/gcc/gcc/config/i386/nto.h

## Purpose
This header customizes GCC’s i386 target for QNX Neutrino. It establishes OS predefined macros and assertions, selects the POSIX thread model, sets start/end/link specs, adjusts basic C type definitions, and enables POSIX I/O assumptions.

## Important APIs/Data Structures
Important interfaces are `DEFAULT_PCC_STRUCT_RETURN`, `TARGET_OS_CPP_BUILTINS`, `THREAD_MODEL_SPEC`, `SYSROOT_SUFFIX_SPEC`, `MD_EXEC_PREFIX`, `MD_STARTFILE_PREFIX`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `ASM_SPEC`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `WCHAR_TYPE_SIZE`, and `TARGET_POSIX_IO`.

## Control Flow
Compile-time control distinguishes cross-directory builds from native layout using `CROSS_DIRECTORY_STRUCTURE`. Driver expansion uses the QNX-specific startfile, endfile, and linker strings, while the preprocessor builtin macro block injects QNX and ELF identity macros/assertions.

## Dependencies
The header depends on generic i386 backend defaults plus QNX runtime layout conventions such as `/usr/lib/ldqnx.so.2` and `%R/lib`. It also expects GCC driver machinery to consume the spec strings exactly.

## Integration Points
`nto.h` is the main OS-layer bridge between the generic x86 backend and QNX system toolchain/runtime expectations. It affects preprocessing, linking, startup object selection, and the target C type model.

## Risks
The spec strings are platform-specific and dense, so path or ordering mistakes can cause link failures that are hard to diagnose. Type-model definitions must also remain synchronized with QNX headers to avoid ABI inconsistencies.

## Test/Build Signals
Signals include QNX cross-builds, spec-expansion tests for startup and dynamic-linker selection, and compile-time checks for builtin OS macros and type sizes. Link smoke tests are especially important for this header.
