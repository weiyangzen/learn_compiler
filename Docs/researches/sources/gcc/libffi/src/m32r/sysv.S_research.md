# Research: sources/gcc/libffi/src/m32r/sysv.S

## Purpose
Implements the M32R outbound call stub that allocates the call frame, invokes the C argument packer, loads register arguments, performs the call, and writes back simple return values.

## Important APIs/data structures
- `ffi_call_SYSV`: only exported routine.
- Labels `adjust_stack`, `return_double`, `epilogue`: branch targets for stack adjustment and return classification.

## Control flow
The stub saves caller state, allocates `cif->bytes`, calls `ffi_prep_args`, loads the first four outgoing arguments into registers, adjusts the stack to cover at least the ABI register window, and calls the target function. On return it restores the original frame, reads the return buffer pointer and return-type flag, and stores either a 32-bit or 64-bit result from `r0`/`r1`. Large struct returns are handled indirectly by the C side and hidden pointer.

## Dependencies
Includes `fficonfig.h` and `ffi.h`; depends on the C helper `ffi_prep_args` and the flag meanings chosen by `sources/gcc/libffi/src/m32r/ffi.c`.

## Integration points
Serves as the low-level engine for the M32R `ffi_call` implementation. It assumes the argument image layout produced by `ffi_prep_args`.

## Risks
Only integer and double-width writeback paths exist, so any mismatch in `cif->flags` classification yields wrong returns. The stack-adjustment path also assumes ABI details that are not revalidated in C.

## Test/build signals
Requires M32R assembler support. Good runtime tests cover empty calls, calls with more than four arguments, 64-bit returns, and struct returns that use the hidden pointer path.
