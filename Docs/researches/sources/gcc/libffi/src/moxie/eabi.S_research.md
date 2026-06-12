# Research: sources/gcc/libffi/src/moxie/eabi.S

## Purpose
Provides the Moxie outbound call assembly glue for libffi’s EABI path.

## Important APIs/data structures
- `ffi_call_EABI`: sole exported routine.
- Labels `ret2reg`, `retstruct`, `retdone`: return dispatch points.

## Control flow
The stub saves a few caller registers, stores its incoming metadata on the stack, allocates the outgoing argument area, and calls `ffi_prep_args`. It then reloads up to six argument registers from the prepared stack image and calls the target function pointer. After the call it interprets `flags`: `-1` means struct return by caller-provided memory, values up to `4` are stored from `r0`, and larger scalar results store both `r0` and `r1` into the return buffer before unwinding.

## Dependencies
Includes `fficonfig.h` and `ffi.h`. It expects the Moxie C backend to provide `ffi_prep_args_EABI`/`ffi_prep_args` and compatible flag meanings.

## Integration points
Acts as the low-level execution helper for the Moxie libffi port. The hidden struct-return convention and scalar-size flag contract must match the companion C code.

## Risks
The file is minimal and assumes a very small set of return classes. If the C side ever adds richer classification, this stub will silently mishandle results. It also directly restores registers relative to frame layout assumptions.

## Test/build signals
Requires Moxie assembler support. Useful tests are simple scalar calls, multiword returns, and memory-return struct cases.
