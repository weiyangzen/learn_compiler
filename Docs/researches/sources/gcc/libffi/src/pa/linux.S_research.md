# Research: sources/gcc/libffi/src/pa/linux.S

## Purpose
This assembly file is the Linux PA32 counterpart to `hpux32.S`. It performs the low-level outbound call and closure entry mechanics for the Linux PA-RISC ABI and carries Linux-specific unwind metadata formatting.

## Important APIs/Data Structures
- `ffi_call_pa32`
- `ffi_closure_pa32`
- Return-value jump table indexed from adjusted PA flags
- `.eh_frame` unwind sections for both functions

## Control Flow
The call path mirrors HP-UX PA32: save frame state, build the prep frame, call `ffi_prep_args_pa32`, reload prepared register arguments, call `$$dyncall`, then use `flags` to choose a return-value store sequence. The closure path saves incoming argument registers into the caller frame, loads the closure pointer from `%r19`, invokes `ffi_closure_inner_pa32`, and returns with `%ret0/%ret1` sourced from the helper-updated save area.

## Dependencies
- Includes `fficonfig.h` and `ffi.h`.
- Imports `ffi_prep_args_pa32` and `ffi_closure_inner_pa32`.
- Uses Linux ELF unwind metadata instead of HP-UX private section conventions.

## Integration Points
- Shares return-flag and stack-layout contracts with `pa/ffi.c`.
- The closure trampoline installed by `ffi_prep_closure_loc` ultimately targets `ffi_closure_pa32`.

## Risks
- Linux indirect-call behavior for floating-point closure arguments is handled in C, so this file and `ffi_closure_inner_pa32` must remain in sync.
- The jump table is manually ordered against generic and PA-specific type codes, which is brittle during type-system changes.

## Test/Build Signals
- Presence of `.note.GNU-stack` and `.eh_frame` indicates ELF/Linux integration concerns beyond raw code generation.
- Call and closure smoke tests on Linux PA32 should exercise the same small-struct return sizes as HP-UX because the jump-table logic is duplicated here.
