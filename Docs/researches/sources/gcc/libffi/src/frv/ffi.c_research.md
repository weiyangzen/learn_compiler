# Research: sources/gcc/libffi/src/frv/ffi.c

## Purpose
Implements the FR-V libffi call and closure runtime. It marshals arguments for `FFI_EABI`, classifies return handling, invokes the assembly call stub, and builds executable trampolines for closures.

## Important APIs/data structures
- `ffi_prep_args(char *stack, extended_cif *ecif)`: packs arguments into the ABI stack/register image and returns the stack pointer boundary used by the assembly stub.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: encodes return handling in `cif->flags` and aligns `cif->bytes`.
- `ffi_call(...)`: fills `extended_cif`, allocates struct return storage when needed, and calls `ffi_call_EABI`.
- `ffi_closure_eabi(...)`: reconstructs argument pointers from FR-V register and stack state, calls user closure code, and writes return registers.
- `ffi_prep_closure_loc(...)`: emits the closure trampoline, including FDPIC and non-FDPIC variants.

## Control flow
`ffi_call` prepares `extended_cif`, then `ffi_call_EABI` allocates call space and calls back into `ffi_prep_args`. `ffi_prep_args` widens small integers to `int`, passes structs by pointer or inline copy depending on size rules, and reports where stack arguments begin after the register window. Closure calls enter `ffi_closure_eabi`, which snapshots six argument registers, switches to stack arguments after the register block, invokes `closure->fun`, and copies scalar returns back to `gr8` and `gr9`.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `alloca`, `memcpy`, and the external assembly symbol `ffi_call_EABI`. The closure path also depends on FR-V register naming conventions and optional `__FRV_FDPIC__` code generation.

## Integration points
This file is paired with `sources/gcc/libffi/src/frv/ffitarget.h` for ABI and trampoline-size definitions. It feeds call frames to the FR-V assembly glue and is consumed by higher-level libffi entry points through the generic `ffi_call`/closure API.

## Risks
Small-struct and subword handling are ABI-sensitive and partly encoded with manual byte offsets. The commented-out float special case suggests historical uncertainty around register vs stack float promotion. Trampoline generation is raw instruction synthesis, so any FR-V ABI or FDPIC mismatch will break closures at runtime.

## Test/build signals
Build is only viable on FR-V targets with matching assembler support. `FFI_ASSERT` guards unsupported ABI or type cases. No tests live in this file; confidence depends on libffi call/closure regression coverage for FR-V and on successful instruction-cache flushing after trampoline emission.
