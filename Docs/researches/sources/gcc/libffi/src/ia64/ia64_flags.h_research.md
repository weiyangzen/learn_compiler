# Research: sources/gcc/libffi/src/ia64/ia64_flags.h

## Purpose
Defines IA-64-private flag encodings shared between C and assembly for nontrivial return types.

## Important APIs/data structures
- `FFI_IA64_TYPE_SMALL_STRUCT`: marks small structs returned in integer registers.
- `FFI_IA64_TYPE_HFA_FLOAT`, `FFI_IA64_TYPE_HFA_DOUBLE`, `FFI_IA64_TYPE_HFA_LDOUBLE`: mark homogeneous floating aggregates returned through FP registers.

## Control flow
The macros are packed into the low byte of `cif->flags` while size travels in higher bits. `ffi_prep_cif_machdep_core` sets them and `unix.S` dispatches on them when storing or reloading results.

## Dependencies
Depends on `FFI_TYPE_LAST` from the public libffi type enum. It is included by both `ffi.c` and `unix.S`.

## Integration points
This header is the contract layer between IA-64 classification logic in C and the assembly jump tables that materialize returns.

## Risks
Changing any numeric code without updating assembly labels breaks return-value decoding immediately. The scheme also assumes the flag low byte remains free for target-private extensions.

## Test/build signals
No independent build logic exists; correctness is only observable through IA-64 return-value tests covering small structs and HFAs.
