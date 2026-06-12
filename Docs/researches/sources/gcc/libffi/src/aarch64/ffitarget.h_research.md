# Research: sources/gcc/libffi/src/aarch64/ffitarget.h

## Purpose
This header publishes the AArch64 target contract between libffi's public API and its backend implementation. It defines the AArch64 ABI enumeration, argument types, closure support flags, trampoline sizes, and target-specific `ffi_cif` extensions.

## Important APIs/Data Structures
Key definitions are `ffi_arg`, `ffi_sarg`, `FFI_SIZEOF_ARG`, enum `ffi_abi` with `FFI_SYSV` and `FFI_WIN64`, `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, `FFI_TRAMPOLINE_CLOSURE_OFFSET`, `FFI_EXTRA_CIF_FIELDS`, `FFI_TARGET_SPECIFIC_VARIADIC`, `FFI_GO_CLOSURES`, and `FFI_TARGET_HAS_COMPLEX_TYPE`.

## Control Flow
This file is purely preprocessor-driven. It selects data model details for ILP32 versus LP64, chooses the default ABI based on `_WIN32`, then branches on trampoline-table support, Apple versus Windows `ffi_cif` extensions, and whether Go closures are safe on the platform.

## Dependencies
It depends on inclusion through `ffi.h`, not direct inclusion, and on configure-provided feature macros like `FFI_EXEC_TRAMPOLINE_TABLE`. It is tightly coupled to `src/aarch64/ffi.c` and the assembly backends because they interpret the same ABI and trampoline constants.

## Integration Points
`configure.ac` selects this file through `include/ffitarget.h`, and the AArch64 backend consumes the extra CIF fields (`is_variadic` on Windows, `aarch64_nfixedargs` on Apple) to implement platform-specific varargs handling. Trampoline size constants must match the machine code emitted or copied by the C and assembly files.

## Risks
A mismatch between these compile-time constants and the backend code breaks ABI compatibility in subtle ways, especially for closures and variadic calls. The conditional Go-closure enablement around x18 reservation is also easy to get wrong if platform rules change.

## Test/Build Signals
Successful compilation of the AArch64 backend and correct public-header installation are the build signals here. Runtime validation needs ABI-sensitive tests that confirm the selected default ABI, trampoline sizing, and target-specific variadic fields are interpreted correctly.
