# Research: sources/gcc/libffi/src/pa/ffi.c

## Purpose
This file implements 32-bit PA-RISC `libffi` support for HP-UX/Linux style PA32 ABIs. It sizes the custom stack frame, marshals arguments into PA register/stack slots, classifies return modes including small structs, performs calls through assembly, and handles closure decoding/trampolines.

## Important APIs/Data Structures
- `ffi_prep_args_pa32(UINT32 *stack, extended_cif *ecif, unsigned bytes)`: writes integer, FP, struct, and pointer arguments into PA stack slots and primes FP registers for the first eligible arguments.
- `ffi_size_stack_pa32(ffi_cif *cif)`: computes PA-specific stack size in slots, respecting register/stack holes for aligned 64-bit values.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: maps return types into PA-specific `cif->flags`, including negative small-struct markers.
- `ffi_call(...)`: bounce-copies large struct arguments and dispatches to `ffi_call_pa32`.
- `ffi_closure_inner_pa32(...)`: inverse marshaler for closures.
- `ffi_prep_closure_loc(...)`: builds a PA function-descriptor-based trampoline.

## Control Flow
Outbound calls start in `ffi_call`, which prepares any by-value copies for structs larger than 8 bytes and allocates struct return storage when needed. `ffi_prep_cif_machdep` picks a return flag, then `ffi_size_stack_pa32` computes the special PA frame size. The assembly stub invokes `ffi_prep_args_pa32`, which writes slots from `FIRST_ARG_SLOT` downward, aligns 64-bit values, mirrors floating-point inputs into `fr4`-`fr7`, and right-justifies small structs. Closures follow the reverse path in `ffi_closure_inner_pa32`, reconstructing each `avalue`, calling `closure->fun`, and then writing the result back into the caller-visible stack/register image according to the PA return flag.

## Dependencies
- `ffi.h`, `ffi_common.h`, `stdlib.h`, `stdio.h`.
- Inline PA floating-point load/store helpers (`fldw`, `fldd`, `fstw`, `fstd`).
- External assembly entry points `ffi_call_pa32` and `ffi_closure_pa32`.

## Integration Points
- Depends on `pa/ffitarget.h` for ABI enum values and small-struct negative flag constants.
- The assembly jump tables in `linux.S` and `hpux32.S` must agree with this file’s `cif->flags` encoding.
- Trampoline layout references PA function descriptor conventions and the `ffi_closure_pa32` descriptor.

## Risks
- PA argument allocation deliberately creates holes for alignment; any mismatch between C slot accounting and assembly loads corrupts calls.
- Small-struct return handling is tightly encoded through negative pseudo-types and right-justified byte copies.
- Linux closure handling patches floating-point arguments back from hardware FP registers because indirect calls pass them differently, which is easy to regress.

## Test/Build Signals
- Debug output and `FFI_ASSERT` provide local sanity checks, but most correctness is ABI-level.
- The file is sensitive to `PA_HPUX` vs `PA_LINUX` compile-time paths, so both variants need coverage.
- Closure tests are important because this file not only parses arguments but also rewrites result bytes for multiple small-struct cases.
