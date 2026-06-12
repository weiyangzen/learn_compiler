# Research: sources/gcc/libffi/src/or1k/sysv.S

## Purpose
This assembly file is the OpenRISC SYSV call stub. It owns the mechanics of reserving stack space, invoking the argument-preparation hook, loading register arguments, calling the target function, and copying raw return registers into the user buffer.

## Important APIs/Data Structures
- `ffi_call_SYSV`: sole exported routine in this file.
- Inputs: stack size in `r3`, `extended_cif *` in `r4`, `ffi_prep_args` in `r5`, return-value buffer in `r6`, target function in `r7`, return flag in `r8`.

## Control Flow
The stub saves working registers, allocates the requested stack area, and calls `ffi_prep_args` with the new stack pointer and CIF. It then loads six argument registers (`r3`-`r8`) from the prepared stack image, restores `r1` from the return address register used by the call hook, and jumps to the user function. After the call, it branches on the return flag: struct returns are left alone, 64-bit returns store both `r11` and `r12`, and scalar 32-bit returns store only `r11`.

## Dependencies
- Includes `fficonfig.h` and `ffi.h`.
- Called from `or1k/ffi.c`.
- Assumes the C code encodes return policy in `cif->flags` using `FFI_TYPE_STRUCT` and `FFI_TYPE_UINT64`.

## Integration Points
- The stack image layout must match `ffi_prep_args`.
- Return-value storage semantics must match the closure code that later reconstructs `r11/r12` for callbacks.

## Risks
- This file hardcodes return-class tests against generic `FFI_TYPE_*` values, so target-side flag conventions cannot change independently.
- The transition from temporary stack frame to actual call stack relies on the hook leaving a valid updated pointer in `r11`.
- There is no separate closure entry here; closure behavior lives in C plus generated trampolines, so call and closure assumptions can drift if not tested together.

## Test/Build Signals
- A successful OpenRISC build should emit this symbol and link it against `or1k/ffi.c`.
- The lack of closure code here narrows validation scope: this file is exercised primarily by outbound `ffi_call` tests, especially 64-bit and struct returns.
