# Research: sources/gcc/libffi/src/aarch64/win64_armasm.S

## Purpose
This is the Windows ARM64 variant of libffi's AArch64 assembly glue. It mirrors the responsibilities of `sysv.S` but is written for Microsoft's assembler, unwind metadata format, and Win64 ARM64 calling-convention environment.

## Important APIs/Data Structures
Key exported symbols are `ffi_call_SYSV`, `ffi_closure_SYSV`, `ffi_closure_SYSV_V`, `ffi_go_closure_SYSV`, `ffi_go_closure_SYSV_V`, `extend_hfa_type`, and `compress_hfa_type`. It uses the same `AARCH64_RET_*`, `AARCH64_FLAG_ARG_V`, `CALL_CONTEXT_SIZE`, and closure-frame sizes as the C backend, but wrapped in `ksarm64.h` macros like `NESTED_ENTRY`, `PROLOG_SAVE_REG_PAIR`, and `EPILOG_RETURN`.

## Control Flow
`ffi_call_SYSV` restores the caller-prepared frame, loads vector and core argument registers, calls the target through `blr`, then dispatches on the return-type code to store the result. Closure entries save the incoming machine state, load the closure metadata, call `ffi_closure_SYSV_inner`, and decode the returned flag into register reloads before the Windows unwind-aware epilogue. The bottom of the file also provides assembly implementations of `extend_hfa_type` and `compress_hfa_type` for MSVC, replacing the inline-assembly versions used on non-MSVC AArch64.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, `ffi_cfi.h`, `internal.h`, and Microsoft's `ksarm64.h` unwind macro set. The semantics are paired with `src/aarch64/ffi.c`, which prepares frames and invokes the HFA helper entry points when `_MSC_VER` is active.

## Integration Points
This file is the Windows-specific execution layer for the same AArch64 backend described by `ffitarget.h` and `internal.h`. It exists because the generic GNU-style assembly in `sysv.S` is not directly consumable by the MSVC assembler or Windows unwind ecosystem.

## Risks
Because it duplicates the core AArch64 tables in a different assembler dialect, backend drift between `sysv.S` and this file is a real maintenance risk. The HFA helper routines are another synchronization hotspot because the C backend assumes their register-packing behavior exactly matches the non-MSVC inline-assembly path.

## Test/Build Signals
The main build signal is successful assembly through `armasm64` via `msvcc.sh`. Runtime signals are Windows ARM64 call and closure tests, especially HFAs, small integer extension cases, and unwinding through closure entry points.
