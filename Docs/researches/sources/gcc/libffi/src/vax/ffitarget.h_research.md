# Research: sources/gcc/libffi/src/vax/ffitarget.h

## Purpose
This header defines the VAX-specific libffi target contract exposed through `ffi.h`: argument scalar types, ABI enumeration, and closure/trampoline capability flags.

## Important APIs/data structures
- Typedefs: `ffi_arg`, `ffi_sarg`.
- ABI enum: `FFI_ELFBSD` as both the only supported ABI and the default.
- Capability macros: `FFI_CLOSURES`, `FFI_TRAMPOLINE_SIZE`, `FFI_NATIVE_RAW_API`.

## Control flow
- There is no runtime control flow; the header shapes compilation.
- `LIBFFI_ASM` guards omit C typedefs when included from assembly sources.

## Dependencies
- Included indirectly via `ffi.h`.
- Consumed by both `vax/ffi.c` and `vax/elfbsd.S`.

## Integration points
- `FFI_TRAMPOLINE_SIZE` constrains how much code `ffi_prep_closure_loc` can write.
- The ABI enum is used by `ffi_prep_cif_machdep`, `ffi_call`, and closure preparation to validate callers.
- Closure support macros enable generic libffi codepaths that allocate and expose closures.

## Risks
- If the trampoline size or ABI enum changes without matching C/assembly updates, closure setup will break.
- Because only one ABI is declared, accidental use of another enum value must be rejected elsewhere.

## Test/build signals
- The header's minimality is itself a signal: VAX support is narrow and specialized.
- `FFI_NATIVE_RAW_API 0` tells the build and tests not to expect raw closure support on this target.
