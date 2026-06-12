# Research: sources/gcc/libffi/src/arc/ffitarget.h

## Purpose
This header defines the ARC public target configuration for libffi. It selects the ABI enum by pointer size, exposes argument-word types, and publishes closure/trampoline capabilities.

## Important APIs/Data Structures
Key definitions are `ffi_arg`, `ffi_sarg`, enum `ffi_abi` with `FFI_ARCOMPACT` or `FFI_ARC64`, `FFI_CLOSURES`, `FFI_GO_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, and `FFI_NATIVE_RAW_API`.

## Control Flow
The only logic is compile-time selection. If `__SIZEOF_POINTER__ == 8`, the default ABI becomes `FFI_ARC64` and the trampoline size is 24 bytes; otherwise the default ABI is `FFI_ARCOMPACT` and the trampoline size is 12 bytes.

## Dependencies
It depends on inclusion through `ffi.h` and on compiler-provided pointer-size macros. It is consumed directly by the ARC C and assembly backends.

## Integration Points
The chosen ABI and trampoline size have to match the conditional instruction sequences emitted in `src/arc/ffi.c` and the stack/register conventions used in `src/arc/arcompact.S`. Go-closure enablement also informs whether `ffi_call_go` and `ffi_go_closure_asm` are part of the active backend contract.

## Risks
Because pointer size drives both ABI naming and trampoline size, cross-compiling with inconsistent target macros would misconfigure the backend immediately. The public header is also the only place downstream code learns which ARC ABI enum values exist.

## Test/Build Signals
Compilation for both ARC32 and ARC64 is the build signal. Runtime validation should confirm that the installed `ffitarget.h` selects the same trampoline size and ABI enum the backend actually implements.
