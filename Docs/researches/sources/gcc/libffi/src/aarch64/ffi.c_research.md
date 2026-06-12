# Research: sources/gcc/libffi/src/aarch64/ffi.c

## Purpose
This is libffi's AArch64 C backend. It classifies return/argument types for the AArch64 ABI, marshals call arguments into the register/stack layout expected by the assembly stubs, and implements closure/trampoline setup and callback argument reconstruction.

## Important APIs/Data Structures
Key routines are `ffi_prep_cif_machdep`, `ffi_prep_cif_machdep_var`, `ffi_call`, `ffi_call_int`, `ffi_prep_closure_loc`, `ffi_prep_go_closure`, and `ffi_closure_SYSV_inner`. Important helpers are `is_hfa0`, `is_hfa1`, `is_vfp_type`, `extend_integer_type`, `extend_hfa_type`, `compress_hfa_type`, `allocate_to_stack`, and `allocate_int_to_reg_or_stack`. Core data structures are `struct call_context` with eight vector and eight integer argument slots and `struct arg_state` tracking register/stack allocation.

## Control Flow
`ffi_prep_cif_machdep` computes `cif->flags` and aligned stack size from the return type and whether any arguments use vector registers. `ffi_call_int` allocates a contiguous call frame, walks every argument, places scalars/HFAs/structures into `call_context` or stack spill area according to the ABI, then invokes `ffi_call_SYSV` in assembly and copies back synthesized return values when necessary. Closure setup builds either static, table-based, or dynamic trampolines; when invoked, assembly saves the machine context and enters `ffi_closure_SYSV_inner`, which rebuilds `avalue[]`, forwards to the user callback, and returns flags describing how assembly should publish the result.

## Dependencies
It depends on `ffi.h`, `ffi_common.h`, `internal.h`, `tramp.h`, optional Windows cache flushing, optional Apple pointer-auth headers, and the AArch64 assembly files `sysv.S` or `win64_armasm.S`. Trampoline behavior also depends on configure-time defines for exec tables and static trampolines.

## Integration Points
This file is the C half of the AArch64 backend; `internal.h` defines the flag encoding shared with assembly, `ffitarget.h` defines the public ABI constants, and `sysv.S`/`win64_armasm.S` implement the actual call/closure register choreography. Apple and Windows-specific branches show that this one file is the portability hub for multiple AArch64 calling-convention variants.

## Risks
The HFA/HVA classification and small-aggregate return handling are easy places for ABI drift because the logic is highly encoded and split across C and assembly. Variadic behavior diverges between Apple, generic SysV, and Win64 AArch64 paths, so regressions can hide until a specific OS and call shape is exercised.

## Test/Build Signals
Strong signals are passing call and closure tests for scalar, HFA, small-struct, large-struct, and variadic cases on Linux, Apple, and Windows AArch64. Build-time success also depends on trampoline mode agreeing with configure-time security policy and on instruction-cache invalidation being available on the host toolchain.
