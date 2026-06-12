# Research: sources/gcc/libffi/src/arm/ffi.c

## Purpose
This is libffi's ARM backend in C. It implements both the base SYSV ARM calling convention and the VFP hard-float variant, including argument layout, return classification, closure setup, incoming callback reconstruction, VFP homogeneous aggregate handling, and optional static or dynamic trampolines.

## Important APIs/Data Structures
Important routines are `ffi_prep_cif_machdep`, `ffi_prep_cif_machdep_var`, `ffi_call`, `ffi_call_int`, `ffi_prep_args_SYSV`, `ffi_prep_args_VFP`, `ffi_prep_incoming_args_SYSV`, `ffi_prep_incoming_args_VFP`, `ffi_prep_closure_loc`, `ffi_prep_go_closure`, `ffi_closure_inner_SYSV`, `ffi_closure_inner_VFP`, `vfp_type_p`, `place_vfp_arg`, and `layout_vfp_args`. Important data structures are `struct call_frame` and `struct closure_frame`, along with the extra `ffi_cif` VFP fields declared in `ffitarget.h`.

## Control Flow
`ffi_prep_cif_machdep` classifies the return path and stack size, and for VFP calls precomputes which VFP argument registers are used. `ffi_call_int` decides whether a hidden structure-return buffer or temporary result space is needed, allocates stack/VFP scratch space, serializes arguments using either the SYSV or VFP path, then calls the matching assembly stub. Closure setup chooses a SYSV or VFP closure entry, optionally uses static or table-based trampolines, and stores callback metadata. On callback, assembly saves registers into a `closure_frame`, then `ffi_closure_inner_*` rebuilds `avalue[]`, invokes the user function, and returns the flag telling assembly how to publish the result.

## Dependencies
It depends on `ffi.h`, `ffi_common.h`, `tramp.h`, `internal.h`, optional Windows headers, optional FreeBSD/QNX cache-flush facilities, and the assembly stubs in `sysv.S` or `sysv_msvc_arm32.S`. VFP behavior also depends on the ABI constants and extra CIF fields in `ffitarget.h`.

## Integration Points
This file is the policy layer for the ARM backend: `ffitarget.h` defines the public ABI shape, `internal.h` defines return/trampoline constants, and the assembly files do the real register motion. The executable-trampoline strategy is also controlled by `configure.ac` and the shared `tramp.h` API.

## Risks
This backend has the highest branching surface in the batch: SYSV versus VFP, Win32 versus Unix-like, tramp-table versus static tramp versus dynamic tramp, and normal versus variadic calls. HFAs, mixed core/VFP argument placement, and small-struct return handling are the most likely places for subtle ABI bugs.

## Test/Build Signals
Key signals are call and closure tests that cover soft-float, hard-float, small and large structs, variadic calls, and trampoline execution on Unix and Windows ARM32. Build success also requires cache-flush support on platforms that emit dynamic trampolines at runtime.
