# Research: sources/gcc/libffi/src/x86/sysv_intel.S

## Purpose
This file is the MSVC/MASM Intel-syntax counterpart to `x86/sysv.S`. It provides the same 32-bit x86 libffi call, closure, and optional raw-closure machinery for toolchains that cannot assemble the GNU-syntax version.

## Important APIs/data structures
- Mirrors the major exported entry points from `sysv.S`, including `@ffi_call_i386@8`, `ffi_closure_i386`, `ffi_closure_STDCALL`, `ffi_closure_REGISTER`, Go closure entry points, and optional raw closure symbols.
- Consumes the same return-code constants and trampoline metadata from `internal.h`.

## Control flow
The logic is structurally the same as the GNU-syntax file: `@ffi_call_i386@8` switches to the prepared argument stack, calls the target, and stores results via a jump table; closure entry points spill state, call `ffi_closure_inner`, then return according to the encoded x86 return mode and stack-pop count. The Intel-syntax file is effectively a transliteration rather than a different algorithm.

## Dependencies
- Built only under `_MSC_VER` on 32-bit x86.
- Includes `<fficonfig.h>`, `<ffi.h>`, `<ffi_cfi.h>`, and `internal.h`.
- Pairs with `x86/ffi.c` exactly as `sysv.S` does.

## Integration points
This file exists so the same `x86/ffi.c` logic can link on MSVC-style assembler environments. Its exported names and stack/register conventions must remain consistent with both the C backend and the MASM toolchain's decoration rules.

## Risks
Because it mirrors `sysv.S`, the primary risk is divergence: a bug fix or trampoline-layout change in the GNU-syntax file can be missed here. The Intel-syntax file also depends on MASM-specific directives and may have slightly different encoding constraints, especially around floating returns and unwind annotations.

## Test/build signals
The strongest signal is parity with `sysv.S` in built symbols and behavior. Successful MSVC-based x86 builds and passing x86 call/closure tests are the effective validation, since this file intentionally duplicates another backend in a different assembler syntax.
