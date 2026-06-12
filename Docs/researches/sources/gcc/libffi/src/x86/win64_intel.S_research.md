# Research: sources/gcc/libffi/src/x86/win64_intel.S

## Purpose
This file is the Intel-syntax/MASM counterpart to `x86/win64.S`. It provides the same Win64 call and closure machinery for assembler environments that use MASM syntax and directives.

## Important APIs/data structures
- Mirrors `ffi_call_win64`, `ffi_closure_win64`, `ffi_go_closure_win64`, and optional `ffi_closure_win64_alt`.
- Uses the same flag encoding and small-struct return cases as `x86/ffiw64.c` and `x86/win64.S`.

## Control flow
The logic matches the GNU-syntax implementation: install the prepared frame, load the first four ABI argument slots into both integer and XMM registers, call the target, and dispatch through a return jump table; for closures, spill incoming argument views, call `ffi_closure_win64_inner`, and reload return registers from the buffered frame.

## Dependencies
- Includes `<fficonfig.h>`, `<ffi.h>`, `<ffi_cfi.h>`, and `asmnames.h`.
- Depends on MASM syntax and the same C-side frame layouts as `x86/win64.S`.

## Integration points
This file exists for toolchain portability rather than new behavior. It lets the same `x86/ffiw64.c` backend work in environments where GNU assembler syntax is unavailable.

## Risks
The risk is maintenance drift from `win64.S`. Because the two files encode the same ABI logic in different syntaxes, fixes to trampoline layout, return tables, or closure framing must be mirrored carefully.

## Test/build signals
The effective validation is successful Win64 Intel-syntax builds and parity with the GNU-syntax backend under the same libffi tests. Any mismatch usually appears as assembler-only regressions on MASM-based toolchains.
