# Research: sources/gcc/libffi/src/or1k/ffi.c

## Purpose
This file implements `libffi` support for OpenRISC SYSV, including argument serialization, variadic-call handling, return classification, closure decoding, and trampoline generation.

## Important APIs/Data Structures
- `ffi_prep_args(char *stack, extended_cif *ecif)`: writes arguments into the outbound frame, with special handling for variadic boundaries and non-splittable 8-byte values.
- `ffi_call(...)`: sizes the stack frame manually, bounce-copies struct arguments, and dispatches to `ffi_call_SYSV`.
- `ffi_closure_SYSV(...)`: reconstructs `avalue` from registers plus stack overflow area and writes return registers for scalar returns.
- `ffi_prep_closure_loc(...)`: emits a short instruction trampoline targeting `ffi_closure_SYSV`.
- `ffi_prep_cif_machdep` and `ffi_prep_cif_machdep_var`: set return flags and `nfixedargs`.

## Control Flow
`ffi_call` first computes stack size from argument types, with extra space for variadic calls and hidden struct returns. `ffi_prep_args` then lays out arguments, forcing variadic arguments onto the stack once fixed arguments are exhausted and ensuring 8-byte values are not split across the register/stack boundary. Closure calls arrive in `ffi_closure_SYSV`, which mirrors that same boundary logic while rebuilding `avalue`, then writes result registers directly through inline assembly for non-struct returns.

## Dependencies
- `ffi.h`, `ffi_common.h`, `memcpy`, `alloca`.
- Assembly helper `ffi_call_SYSV` in `or1k/sysv.S`.
- Target-specific extra CIF field `nfixedargs`.

## Integration Points
- Pairs with `or1k/ffitarget.h` for ABI selection and variadic metadata.
- The trampoline writes `r13` with the closure pointer and `r15` with `ffi_closure_SYSV`, matching the assembly and inline-register assumptions in the closure path.

## Risks
- Variadic handling depends on `nfixedargs`; incorrect machine-independent setup would misplace all trailing arguments.
- The code manually avoids splitting 8-byte arguments across the last register slot, which is a common source of subtle ABI bugs.
- No explicit instruction-cache flush appears after trampoline writes, so runtime environments with non-coherent I-cache behavior may need external guarantees.

## Test/Build Signals
- `ffi_prep_cif_machdep_var` is a strong signal that variadic test coverage matters for this port.
- Return classification distinguishes struct and 64-bit scalar cases via `cif->flags`; closure and call paths both depend on those flags staying synchronized.
- Unsupported types hit `FFI_ASSERT`, but end-to-end ABI tests remain the real validation layer.
