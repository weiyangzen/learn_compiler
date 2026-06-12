# Research: sources/gcc/libffi/src/arm/sysv_msvc_arm32.S

## Purpose
This file is the MSVC/armasm version of libffi's ARM32 assembly glue. It mirrors the GNU `sysv.S` backend for Windows ARM, using Microsoft assembler syntax and Windows unwind metadata conventions.

## Important APIs/Data Structures
Key entry points are `ffi_call_VFP`, `ffi_call_SYSV`, `ffi_closure_SYSV`, `ffi_go_closure_SYSV`, `ffi_closure_VFP`, `ffi_go_closure_VFP`, `ffi_closure_ret`, and the exported trampoline blob `ffi_arm_trampoline`. It uses `ksarm.h` macros for `NESTED_ENTRY_FFI`, `PROLOG_PUSH`, and `NESTED_END`, plus the shared `ARM_TYPE_*` codes from `internal.h`.

## Control Flow
The file defines fake wrapper entries where needed so Windows can generate unwind metadata, then performs the same essential steps as the GNU assembly: VFP preloading, prepared-stack installation, target call, result-store dispatch, closure register capture, callback into `ffi_closure_inner_*`, and return-register reload. The bottom of the file defines the Windows ARM trampoline bytes in a dedicated `.trampoline` area.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, `ffi_cfi.h`, `internal.h`, and Microsoft's `ksarm.h` macro library. It is paired with `src/arm/ffi.c` and built through the `msvcc.sh` wrapper.

## Integration Points
This file exists because the GNU assembler source cannot be consumed directly by the Microsoft assembler. It preserves the same backend contract so the shared C file can use identical argument layout and return flags on Windows ARM32.

## Risks
This is duplicated logic in a second assembler dialect, which creates maintenance drift risk against `src/arm/sysv.S`. The fake-entry/unwind patterns are also Windows-specific and easy to break without immediately affecting the visible machine code.

## Test/Build Signals
The build signal is successful preprocessing and assembly through `armasm` via `msvcc.sh`. Runtime validation should emphasize Windows ARM32 direct calls, closures, VFP cases, and unwinding across closure entry points.
