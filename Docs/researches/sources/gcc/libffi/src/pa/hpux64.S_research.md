# Research: sources/gcc/libffi/src/pa/hpux64.S

## Purpose
This file provides the HP-UX PA64 assembly implementation for outbound `libffi` calls and closure entry/return handling, including a wider jump table for 1-16 byte small-struct returns.

## Important APIs/Data Structures
- `ffi_call_pa64`
- `ffi_closure_pa64`
- PA64 return jump table covering void, integers, FP, long double, pointers, large structs, and small structs up to 16 bytes

## Control Flow
`ffi_call_pa64` saves the PA64 frame, allocates argument space plus a prep frame, calls `ffi_prep_args_pa64`, loads argument registers `r26`-`r19`, loads the function descriptor to recover code and GP, and branches through `bve,l`. After the call it sign-extends the return flag, offsets it into the jump table, and stores results into the user buffer using scalar, FP, long double, or byte-copy handlers for small structs. `ffi_closure_pa64` saves the incoming register arguments, loads the closure pointer from `%r21`, calls `ffi_closure_inner_pa64`, then returns with the values that helper wrote into the saved result area.

## Dependencies
- Assembly includes `fficonfig.h` and `ffi.h`.
- Imports `ffi_prep_args_pa64` and `ffi_closure_inner_pa64`.
- Depends on PA64 function descriptors to call target functions correctly.

## Integration Points
- The jump table must match the negative small-struct flags emitted by `pa/ffi64.c`.
- Closure trampolines built in `ffi_prep_closure_loc` target `ffi_closure_pa64`.

## Risks
- Function descriptor handling is easy to break because code and GP are loaded separately.
- Small-struct return handling is byte-precise across 16 distinct size cases.
- PA64 stack and argument pointer rules differ sharply from PA32, so shared assumptions across files are risky.

## Test/Build Signals
- The explicit `.size` annotations and separate closure export provide clear link-time targets.
- Return-path complexity makes small-struct and long-double ABI tests especially important on PA64.
