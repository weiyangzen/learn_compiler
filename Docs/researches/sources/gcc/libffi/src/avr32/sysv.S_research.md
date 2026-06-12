# Research: sources/gcc/libffi/src/avr32/sysv.S

## Purpose
This assembly file is the AVR32 execution layer for libffi. It allocates the outbound argument area, calls the C argument packer, invokes the target function, stores results according to the computed return flag, and serves as the low-level closure entry stub.

## Important APIs/Data Structures
The two central symbols are `ffi_call_SYSV` and `ffi_closure_SYSV`. The code interprets `FFI_TYPE_UINT8`, `FFI_TYPE_UINT16`, `FFI_TYPE_UINT32`, `FFI_TYPE_UINT64`, and the separate `rstruct_flag` passed from the C layer.

## Control Flow
`ffi_call_SYSV` saves live registers, allocates stack space for all prepared arguments plus room for skipped register slots, calls `ffi_prep_args`, loads the first five outbound parameters into registers, calls the target, restores the original stack pointer, then branches on the return flag and structure-return indicator to store the result into the user buffer. `ffi_closure_SYSV` saves its live state, calls the C inner closure helper, then reloads result registers from the temporary frame according to the returned type code.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, and the packing/reconstruction helpers in `src/avr32/ffi.c`. The return-code meanings must match what `ffi_prep_cif_machdep` and `ffi_closure_SYSV_inner` produce.

## Integration Points
This file is the only place where the AVR32 backend actually transitions between libffi-prepared memory and target-call registers. Its closure entry symbol is also embedded directly into the runtime-generated trampoline bytes created in `ffi_prep_closure_loc`.

## Risks
Result publication is split across the scalar-width flag and separate structure-return flag, which makes the dispatch logic easy to misread and easy to break. Because the trampoline is a hard-coded code blob that jumps here, changes to symbol expectations or frame layout can break closures abruptly.

## Test/Build Signals
Successful assembly and correct direct-call result storage for 8/16/32/64-bit returns are the basic signals. Closure tests are especially valuable because they exercise both the assembly entry path and the runtime-written trampoline.
