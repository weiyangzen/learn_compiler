# Research: sources/gcc/libffi/src/arm/ffitarget.h

## Purpose
This header defines libffi's public ARM target configuration. It selects the default ABI, adds ARM-specific `ffi_cif` bookkeeping for VFP argument placement, and advertises closure and trampoline capabilities.

## Important APIs/Data Structures
Important definitions are `ffi_arg`, `ffi_sarg`, enum `ffi_abi` with `FFI_SYSV` and `FFI_VFP`, `FFI_EXTRA_CIF_FIELDS` for `vfp_used`, `vfp_reg_free`, `vfp_nargs`, and `vfp_args[16]`, `FFI_TARGET_SPECIFIC_VARIADIC`, `FFI_TARGET_HAS_COMPLEX_TYPE`, `FFI_CLOSURES`, `FFI_GO_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, `FFI_TRAMPOLINE_CLOSURE_OFFSET`, and `FFI_TRAMPOLINE_CLOSURE_FUNCTION`.

## Control Flow
This file branches at compile time on `__ARM_PCS_VFP` or `_WIN32` to choose the default ABI and on trampoline-table support or Windows to choose the trampoline layout. The extra CIF fields are always present and are filled by the C backend when VFP argument mapping is needed.

## Dependencies
It depends on inclusion through `ffi.h` and on compiler/OS macros such as `_WIN32` and `__ARM_PCS_VFP`. It is consumed by the ARM C and assembly backends in this work item.

## Integration Points
The VFP bookkeeping fields are populated in `src/arm/ffi.c` and interpreted by the VFP call/closure paths. The trampoline-size constants must match the raw code copied in `ffi_prep_closure_loc` and the assembly-side closure expectations.

## Risks
Changing the extra CIF layout would break ABI coordination between generic libffi code and the ARM backend. The combination of Windows-specific and Mach trampoline offsets also means a wrong compile-time branch can corrupt closures without affecting direct calls.

## Test/Build Signals
Build signals are successful ARM backend compilation for soft-float, hard-float, and Windows ARM. Runtime signals come from VFP register-allocation tests, variadic behavior, and closure creation/invocation using the configured trampoline layout.
