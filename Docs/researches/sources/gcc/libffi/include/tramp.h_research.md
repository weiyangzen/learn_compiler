# Research: sources/gcc/libffi/include/tramp.h

## Purpose
This header declares the static trampoline support API used when libffi can bind closures through a prebuilt executable trampoline table instead of writing code bytes into writable memory at runtime.

## Important APIs/Data Structures
The public functions are `ffi_tramp_is_supported`, `ffi_tramp_alloc`, `ffi_tramp_set_parms`, `ffi_tramp_get_addr`, and `ffi_tramp_free`. The API shape implies opaque trampoline storage with explicit lifecycle, parameterization, and executable-address lookup.

## Control Flow
This file contains declarations only. The expected runtime flow is capability check, allocation, parameter installation, address retrieval, and eventual free; architecture backends call these hooks when `FFI_EXEC_STATIC_TRAMP` is active.

## Dependencies
It has no internal dependencies beyond C linkage guards, but its callers depend on configure-time trampoline policy and architecture-specific static trampoline layouts. In this work item the ARM and AArch64 C backends are direct consumers.

## Integration Points
`ffi_prep_closure_loc` in ARM and AArch64 uses this API when a closure already has a static trampoline present. That lets the backend avoid patching instruction bytes directly and instead fill a platform-defined parameter block.

## Risks
The API is tiny but sits at a security-sensitive boundary: it hands out executable entry points and binds data/code pairs. Any mismatch between trampoline size, mapping size, or parameter interpretation across the architecture backend and the trampoline provider will break closures in hard-to-debug ways.

## Test/Build Signals
Build-time signals are whether backends compile with `FFI_EXEC_STATIC_TRAMP` enabled. Runtime validation comes from successfully creating and invoking closures on targets where static trampolines are preferred or required.
