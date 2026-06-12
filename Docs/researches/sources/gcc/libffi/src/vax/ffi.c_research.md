# Research: sources/gcc/libffi/src/vax/ffi.c

## Purpose
This file provides the VAX C-side libffi backend: argument packing, return-type flag selection, top-level `ffi_call`, closure argument reconstruction, and trampoline emission for the ELF BSD ABI.

## Important APIs/data structures
- `ffi_prep_args`: linearizes arguments onto a VAX stack image.
- `ffi_prep_cif_machdep`: maps libffi return types to VAX-specific `CIF_FLAGS_*`.
- `ffi_call`: top-level public call entrypoint for the VAX backend.
- Closure helpers: `ffi_prep_closure_elfbsd`, `ffi_closure_elfbsd_inner`, `ffi_prep_closure_loc`.
- Uses libffi core structures `ffi_cif`, `ffi_closure`, and `extended_cif`.

## Control flow
- `ffi_prep_args` walks `cif->arg_types`, sign-extends small integers to `int`, copies larger objects with alignment padding, and returns a structure-return pointer when needed.
- `ffi_prep_cif_machdep` derives `cif->flags` from the return type and special-cases some nested-struct layouts.
- `ffi_call` builds an `extended_cif`, allocates temporary struct return storage when the caller passes `NULL`, and dispatches to `ffi_call_elfbsd`.
- `ffi_prep_closure_elfbsd` reconstructs `avalue[]` by pointing each argument slot at the incoming VAX call stack.
- `ffi_closure_elfbsd_inner` allocates the argument pointer array, calls the user closure, and returns `cif->flags` so assembly knows how to reload the result.
- `ffi_prep_closure_loc` writes a tiny machine-code trampoline and selects either `ffi_closure_elfbsd` or `ffi_closure_struct_elfbsd` based on the return convention.

## Dependencies
- Includes `ffi.h`, `ffi_common.h`, `stdlib.h`, and `unistd.h`.
- Calls assembly symbols from `vax/elfbsd.S`.
- Uses `memcpy`, `alloca`, and `FFI_ALIGN`.

## Integration points
- `ffitarget.h` defines `FFI_ELFBSD`, closure support, and trampoline size assumptions consumed here.
- The trampoline bytes emitted here must match the assembly entrypoint expectations in `elfbsd.S`.
- All return-flag values must remain synchronized with the assembly code's bit tests.

## Risks
- The file manually emits VAX instruction bytes for trampolines; this is brittle and architecture-specific.
- Struct return detection depends on both type shape and size, so uncommon aggregate layouts are a likely regression area.
- Argument alignment and promotion logic are hand-coded and easy to desynchronize from the actual ABI.

## Test/build signals
- `FFI_ASSERT` guards unsupported cases and bad ABI selections.
- The file is strongly coupled to the VAX assembly backend, making successful assembly/linking a basic build signal.
- No direct tests live here; confidence comes from generic libffi call and closure tests running on VAX.
