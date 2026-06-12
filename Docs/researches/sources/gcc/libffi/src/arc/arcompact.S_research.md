# Research: sources/gcc/libffi/src/arc/arcompact.S

## Purpose
This file is the ARC/ARCompact assembly execution layer for libffi. It moves pre-marshalled argument registers into place for outbound calls and captures incoming registers for closures and Go closures before entering the shared C callback logic.

## Important APIs/Data Structures
Key entry points are `ffi_call_asm`, `ffi_closure_asm`, and `ffi_go_closure_asm`. The file defines pointer-size-sensitive macros such as `PTRS`, `LARG`, `SARG`, `ADDPTR`, and `FRAME_LEN` so one source can target both 32-bit and 64-bit ARC.

## Control Flow
`ffi_call_asm` builds a small frame, swaps in the prepared stack pointer from libffi, loads `r0`-`r7` from the saved register block, calls the target function, then writes back the return registers into the same saved area before restoring the original frame. The closure entry points allocate a local frame, save incoming integer registers, load closure metadata from either the normal closure object or the Go closure object, and call `ffi_closure_inner`; after the callback returns, they reload `r0`/`r1` from the saved area and return.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, optional `machine/asm.h`, and the C backend in `src/arc/ffi.c`. Its pointer-size macros must agree with the ABI assumptions encoded in `src/arc/ffitarget.h`.

## Integration Points
This file is the instruction-level consumer of the `call_context` and closure layouts built in `src/arc/ffi.c`. It is also the only place where the ARC backend actually transitions into and out of the target function or callback.

## Risks
The source has to serve both ARC32 and ARC64 with macro substitution, so pointer-size drift is a risk. Because return values are written back into the saved register block for C to unmarshal, any disagreement about where `r0`/`r1` live will corrupt result decoding.

## Test/Build Signals
ARC call and closure tests for scalar, aggregate, and by-reference cases are the runtime signal. Build-time success comes from assembling this file for both pointer-size configurations with the expected symbol exports.
