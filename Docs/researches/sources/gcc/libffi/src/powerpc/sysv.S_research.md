# Research: sources/gcc/libffi/src/powerpc/sysv.S

## Purpose
This assembly file implements the 32-bit PowerPC foreign-call bridge `ffi_call_SYSV`. It consumes the stack/register image prepared by `ffi_prep_args_SYSV`, performs the target call, and stores the result back according to PowerPC SYSV ABI rules.

## Important APIs/data structures
- Entry point: `ffi_call_SYSV`.
- External C helper: `ffi_prep_args_SYSV`.
- Return labels:
  - `L(done_return_value)`
  - `L(fp_return_value)`
  - `L(float_return_value)`
  - `L(small_struct_return_value)`
- Inputs include the function address, result pointer, flags, closure/static chain, and precomputed stack size.

## Control flow
The prologue saves LR and callee-saved registers, preserves the original stack pointer as an argument pointer, and expands the stack by the byte count passed in `%r8`. It saves `closure`, `flags`, `rvalue`, and `fn` across the setup call, then invokes `ffi_prep_args_SYSV` so the C backend can fill the newly allocated frame with GPR/FPR arguments and overflow stack data.

After setup, it copies selected flag bits into condition register fields, moves the function address into CTR, reloads `%r3`-`%r10` from the prepared GPR save area, optionally reloads `%f1`-`%f8` when FP arguments are present, and executes `bctrl`.

On return, it decodes the stored flags to choose result handling. Scalar integer results are copied from `%r3` and optionally `%r4`-`%r6`; FP results are stored from `%f1`/`%f2`; and small-struct returns write `%r3/%r4` into a bounce buffer for later C-side interpretation. The epilogue restores the saved nonvolatile registers, reloads the previous stack pointer, and returns.

## Dependencies
- `fficonfig.h`, `ffi.h`, and `<powerpc/asm.h>`.
- The 32-bit PowerPC C backend for stack layout and flag-bit definitions.

## Integration points
- Its frame offsets exactly match the layout documented and written by `ffi_prep_args_SYSV` in `ffi_sysv.c`.
- The small-struct return path relies on C-side postprocessing of the bounce buffer.
- The same flag word drives both argument-register reload decisions and return-class dispatch.

## Risks
- The condition-register bit layout is opaque from the assembly alone; any backend flag-bit change can silently break both call setup and return handling.
- Register-pair and FPR loading assume the C helper aligned and populated the frame exactly as expected.
- The closure/static-chain register is saved and restored in a fixed slot, so backend calling-contract changes would ripple here.

## Test/build signals
- The file contains separate `__NO_FPRS__` branches, so soft-float or no-FPR builds remain supported.
- Presence of `L(small_struct_return_value)` confirms the ABI split between direct struct-in-register returns and larger by-reference returns.
- CFI metadata indicates unwind-aware assembly, not just a leaf shim.
