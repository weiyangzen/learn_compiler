# Research: sources/gcc/libffi/src/avr32/ffi.c

## Purpose
This file implements libffi's AVR32 backend in C. It computes AVR32 return classification, serializes outgoing arguments into the register/stack layout expected by the assembly stub, reconstructs incoming closure arguments, and writes the closure trampoline bytes.

## Important APIs/Data Structures
Important routines are `pass_struct_on_stack`, `ffi_prep_args`, `ffi_prep_cif_machdep`, `ffi_call`, `ffi_prep_incoming_args_SYSV`, `ffi_closure_SYSV_inner`, and `ffi_prep_closure_loc`. Important state lives in `extended_cif`, `cif->flags`, and the extra `cif->rstruct_flag` declared in `ffitarget.h`.

## Control Flow
`ffi_prep_cif_machdep` rounds stack size, records whether the return type is structurally returned, and chooses a return flag based on size and scalar kind. `ffi_call` computes total argument size, ensures a structure-return buffer exists when needed, then invokes `ffi_call_SYSV` with `ffi_prep_args`, which maps arguments either to the first five register slots or to the stack based on size and `pass_struct_on_stack`. Closure entry reconstructs argument addresses from the saved register/stack frame, calls the user callback through `ffi_closure_SYSV_inner`, and returns the same flag so assembly knows how to publish the result.

## Dependencies
It depends on `ffi.h`, `ffi_common.h`, `unistd.h`, `asm/unistd.h`, and the AVR32 assembly file `sysv.S`. Dynamic trampoline publishing relies on the Linux `cacheflush` syscall number.

## Integration Points
`ffitarget.h` provides the `rstruct_flag` storage and public ABI enum, while `sysv.S` performs the actual register moves and return publication based on the flags this file computes. The raw trampoline bytes written here jump into `ffi_closure_SYSV` from the assembly file.

## Risks
The register-allocation logic is hand-rolled and uses bit masks and size heuristics, so unusual aggregate layouts are the main risk area. The closure path also mutates arguments in place for narrow integer alignment, which is easy to mishandle on endian-sensitive or packed-struct cases.

## Test/Build Signals
AVR32 direct-call and closure tests for narrow integers, 64-bit values, register-sized structs, and stack-passed structs are the main runtime signals. Successful dynamic trampoline execution also validates that the cache-flush syscall path is correct.
