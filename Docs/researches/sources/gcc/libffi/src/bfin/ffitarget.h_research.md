# Research: sources/gcc/libffi/src/bfin/ffitarget.h

## Purpose
This header defines the public Blackfin target configuration for libffi. It declares the ABI enum and argument-word types used by the generic API layer and the Blackfin backend.

## Important APIs/Data Structures
The important definitions are `ffi_arg`, `ffi_sarg`, and enum `ffi_abi` with `FFI_SYSV` as both the only and default ABI. There are no closure or trampoline feature macros in this file.

## Control Flow
This is a declarative header with no runtime logic. Its main job is to expose the minimal ABI configuration the Blackfin backend expects.

## Dependencies
It depends on inclusion through `ffi.h` and is consumed by `src/bfin/ffi.c` and `src/bfin/sysv.S`. Because it does not advertise closures, the backend contract here is narrower than many other targets in this batch.

## Integration Points
The ABI enum drives generic libffi call setup, and the size/type aliases ensure the C backend interprets word-sized arguments in a Blackfin-compatible way. The lack of extra fields also means the backend relies only on generic `ffi_cif` state plus its internal return flags.

## Risks
The simplicity of the file reduces risk, but it also signals limited feature surface. Assuming closure or trampoline support from this backend based on patterns from other targets would be incorrect.

## Test/Build Signals
The relevant signal is successful Blackfin direct-call builds and tests using the `FFI_SYSV` ABI. Since the header exposes only one ABI, mismatches tend to show up quickly as compile or linkage errors.
