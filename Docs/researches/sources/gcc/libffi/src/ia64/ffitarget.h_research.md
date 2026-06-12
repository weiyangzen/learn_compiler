# Research: sources/gcc/libffi/src/ia64/ffitarget.h

## Purpose
Declares IA-64-specific libffi ABI types and feature switches, including the extra CIF field used for target-specific variadic handling.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: 64-bit carrier types.
- `enum ffi_abi`: exposes `FFI_UNIX` as the supported ABI and default.
- `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE`: enable closure support and define the descriptor-sized trampoline area.
- `FFI_TARGET_SPECIFIC_VARIADIC` and `FFI_EXTRA_CIF_FIELDS unsigned nfixedargs`: extend `ffi_cif` so the IA-64 port can distinguish named from unnamed varargs.

## Control flow
This header drives compile-time layout rather than runtime behavior. The extra CIF field is populated by `ffi_prep_cif_machdep_var` and consumed by IA-64 argument decoding to decide whether FP register rules still apply.

## Dependencies
Must be included via `ffi.h`. Assumes an IA-64 environment where closures are represented by function descriptors rather than inline branch trampolines.

## Integration points
Used by `sources/gcc/libffi/src/ia64/ffi.c` and `unix.S`. The trampoline size comment explicitly ties the constant to the descriptor layout emitted by closure setup.

## Risks
If the CIF extension or trampoline-size contract changes without corresponding C and assembly updates, variadic calls and closures will silently misbehave. The header also assumes all Unix IA-64 variants share one ABI.

## Test/build signals
Build success depends on consistent `ffi_cif` layout across the libffi core and IA-64 port. No runtime logic exists here beyond the inclusion guard.
