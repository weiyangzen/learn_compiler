# Research: sources/gcc/libffi/src/vax/elfbsd.S

## Purpose
This VAX assembly file implements the ELF BSD low-level call stub and closure entrypoints for libffi. It handles VAX-specific CALLS frame construction, function invocation, and return-value marshaling for both ordinary ffi calls and closures.

## Important APIs/data structures
- `ffi_call_elfbsd`: low-level call engine invoked from `vax/ffi.c`.
- `ffi_closure_elfbsd` and `ffi_closure_struct_elfbsd`: closure entrypoints for scalar and struct-return cases.
- Return behavior is keyed by `CIF_FLAGS_CHAR`, `CIF_FLAGS_SHORT`, `CIF_FLAGS_INT`, and `CIF_FLAGS_DINT`.

## Control flow
- `ffi_call_elfbsd` allocates stack space, calls C helper `ffi_prep_args`, builds a VAX CALLS frame based on the callee's entry mask, invokes the target, and then copies the return value into the caller-supplied `rvalue` buffer according to flag bits.
- Struct-return handling passes the structure destination in `%r3/%r1` as needed and falls back to `%r1` when the callee effectively returned a structure reference.
- `ffi_closure_elfbsd` allocates temporary return storage on the stack, calls `ffi_closure_elfbsd_inner`, and then reloads the return value into registers using the same flags.
- `ffi_closure_struct_elfbsd` is the struct-return variant that forwards the caller's structure destination directly.

## Dependencies
- Includes `fficonfig.h` and `ffi.h`.
- Calls into C helpers `ffi_prep_args` and `ffi_closure_elfbsd_inner` from `vax/ffi.c`.
- Assumes VAX ELF BSD calling conventions, especially the procedure entry mask and CALLS frame format.

## Integration points
- Paired tightly with `sources/gcc/libffi/src/vax/ffi.c`, which computes flags and decides whether the struct-return closure entrypoint is needed.
- Consumes the trampoline bytes written by `ffi_prep_closure_loc` in the C file.
- Return flag meanings must stay synchronized with the C-side flag assignment logic.

## Risks
- This code mirrors nontrivial VAX frame rules; small mistakes in saved-register mask handling would break unwinding or calls.
- The scalar/struct return selection is flag-driven, so drift from `vax/ffi.c` would corrupt returns.
- Architecture support is niche, making regression detection harder.

## Test/build signals
- The file is clearly ABI-specialized for `FFI_ELFBSD`.
- Symbol names map exactly to the VAX C backend, which is a strong integration signal.
- No dedicated tests are in this file; relevant libffi call/closure tests would need VAX coverage to validate it.
