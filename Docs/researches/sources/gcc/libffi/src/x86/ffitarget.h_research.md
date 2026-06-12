# Research: sources/gcc/libffi/src/x86/ffitarget.h

## Purpose
This header defines the public x86/x86-64 libffi target contract: carrier types, ABI enum values, closure capabilities, trampoline size, and several target-specific feature flags used by both C and assembly implementations.

## Important APIs/data structures
- `ffi_arg` and `ffi_sarg` typedefs, varying across Win64, x32, and other x86 targets.
- `ffi_abi` enum covering `FFI_SYSV`, `FFI_STDCALL`, `FFI_THISCALL`, `FFI_FASTCALL`, `FFI_REGISTER`, `FFI_MS_CDECL`, `FFI_UNIX64`, `FFI_WIN64`, `FFI_EFI64`, and `FFI_GNUW64` depending on target.
- Feature macros: `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION`, `FFI_TARGET_HAS_COMPLEX_TYPE`, `FFI_CLOSURES`, and `FFI_GO_CLOSURES`.
- Extended type IDs: `FFI_TYPE_SMALL_STRUCT_1B`, `FFI_TYPE_SMALL_STRUCT_2B`, `FFI_TYPE_SMALL_STRUCT_4B`, and `FFI_TYPE_MS_STRUCT`.
- `FFI_TRAMPOLINE_SIZE`, which differs between 32-bit and 64-bit x86 and accounts for CET `ENDBR` instructions.

## Control flow
No runtime control flow exists; all behavior is compile-time. Conditional branches define a different ABI surface for Win64, Unix x86-64, Win32, and generic 32-bit SysV-style targets.

## Dependencies
- Must be included via `ffi.h`.
- Consumed by `x86/ffi.c`, `x86/ffi64.c`, `x86/ffiw64.c`, and all x86 assembly files.
- Uses target/toolchain macros like `X86_WIN64`, `X86_64`, `__x86_64__`, `_MSC_VER`, and `__CET__`.

## Integration points
Every x86 backend file depends on this header's ABI numbering and feature flags. The trampoline size constant must match the bytes written by dynamic closure trampolines and the static trampoline table layouts in the assembly sources.

## Risks
This header is a dense compatibility matrix. Small enum or macro changes can break dispatch between the 32-bit SysV backend, the SysV x86-64 backend, and the Win64/GNUW64 backend. The custom small-struct type IDs are especially important because assembly return jump tables rely on them directly.

## Test/build signals
Compile-time target selection is the main signal. Runtime confirmation comes from passing tests across multiple x86 ABIs, especially closure and small-struct-return cases that depend on these target-specific constants.
