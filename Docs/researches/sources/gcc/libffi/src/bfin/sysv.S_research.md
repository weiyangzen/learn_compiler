# Research: sources/gcc/libffi/src/bfin/sysv.S

## Purpose
This assembly file is the Blackfin direct-call execution layer for libffi. It allocates the argument area, calls the C-side argument packer, invokes the target function with the expected hidden-structure-return behavior, and stores the return value back into the caller's buffer.

## Important APIs/Data Structures
The main symbol is `_ffi_call_SYSV`, with a local `.rettable` jump table keyed by `FFIBFIN_RET_VOID`, `FFIBFIN_RET_BYTE`, `FFIBFIN_RET_HALFWORD`, `FFIBFIN_RET_INT64`, and `FFIBFIN_RET_INT32`. The prologue comments document the calling convention between the generic C layer and this assembly routine.

## Control Flow
The routine saves frame state, allocates `cif->bytes` on the stack for the outbound argument area, and calls `ffi_prep_args` to fill it. It then loads the first few arguments into registers, loads the user function address, installs a hidden structure-return pointer in `P0` when required, and calls the target. After the call it indexes the return jump table and writes the result into `ecif.rvalue` using the width implied by the return class.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, and the C backend in `src/bfin/ffi.c` that computes `cif->flags` and provides `ffi_prep_args`. The toolchain also has a noted naming quirk where function symbols get a leading underscore.

## Integration Points
This file is the runtime executor for the Blackfin backend's simple return-class model. Its return jump table must match the exact numeric constants defined in both `src/bfin/ffi.c` and the local comments.

## Risks
The routine assumes a very specific Blackfin toolchain and calling convention, including GOT/FUNCDESC loading patterns and the underscore name quirk. Hidden-structure-return handling is also implicit in register `P0`, so larger-struct call bugs will likely manifest as memory corruption rather than clean failures.

## Test/Build Signals
The main signal is correct direct-call behavior for each return class in the jump table, especially large-struct returns through `P0`. Successful assembly and linkage with the C backend are the necessary build-time checks.
