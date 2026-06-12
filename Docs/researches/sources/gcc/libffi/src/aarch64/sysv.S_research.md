# Research: sources/gcc/libffi/src/aarch64/sysv.S

## Purpose
This assembly file is the AArch64 SysV/Apple call and closure glue. It performs the actual register loads, stack switching, call dispatch, return-value extraction, closure context capture, and optional trampoline-table/static-trampoline entry handling that the C backend prepares.

## Important APIs/Data Structures
Primary entry points are `ffi_call_SYSV`, `ffi_closure_SYSV`, `ffi_closure_SYSV_V`, `ffi_go_closure_SYSV`, `ffi_go_closure_SYSV_V`, and the optional `ffi_closure_*_alt` and `trampoline_code_table`. It consumes `CALL_CONTEXT_SIZE`, `AARCH64_RET_*`, `AARCH64_FLAG_ARG_V`, and PAC/BTI helper macros from `internal.h`.

## Control Flow
`ffi_call_SYSV` installs the caller-prepared frame, loads vector registers if the flag says they are used, loads integer registers and the hidden structure-return pointer, switches to the prepared stack, calls the target function, then jumps through a return-type dispatch table to store the result into the caller-provided buffer. Closure entry points save incoming argument registers to a local frame, call `ffi_closure_SYSV_inner` in C to reconstruct `avalue[]` and execute the user callback, then run a second dispatch table that loads the correct return registers before authenticating and returning. Optional sections implement static trampoline tables, Mach trampoline pages, and GNU property notes for BTI/pointer-auth.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, `ffi_cfi.h`, `internal.h`, and optional `machine/asm.h`. It is tightly bound to `src/aarch64/ffi.c`, which prepares the memory layout this assembly consumes.

## Integration Points
This file is the executable half of the AArch64 backend. The C layer computes flags and populates the call context; this assembly enacts those decisions at instruction level. It also cooperates with configure-time executable-trampoline policy and with Apple/Linux pointer-auth support encoded in `internal.h`.

## Risks
The return dispatch tables are dense and position-dependent, so any mismatch with the C-side flag encoding breaks results immediately. Pointer-auth, BTI, Mach trampoline pages, ILP32 handling, and Go-closure register usage add platform-specific branches that increase the chance of rare OS-specific regressions.

## Test/Build Signals
Good signals are successful assembly on ELF and Mach-O toolchains plus passing closure and direct-call tests for scalar, vector, HFA, aggregate, and variadic cases. Stack unwinding through these frames is also an important quality signal because the file emits conditional CFI metadata.
