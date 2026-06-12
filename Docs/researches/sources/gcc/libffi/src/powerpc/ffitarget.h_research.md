# Research: sources/gcc/libffi/src/powerpc/ffitarget.h

## Purpose
This header defines PowerPC-specific libffi ABI constants, target feature macros, extra pseudo-types, trampoline sizing, and a few target-only structures used by the PowerPC backends and assembly stubs.

## Important APIs/data structures
- `ffi_arg` / `ffi_sarg`: target word-sized argument types.
- `ffi_abi`: PowerPC ABI enumeration, including compatibility values, Linux/AIX/Darwin selectors, and ABI bit flags for soft-float, struct-return, and long-double variants.
- Feature macros: `FFI_CLOSURES`, `FFI_GO_CLOSURES`, `FFI_NATIVE_RAW_API`, `FFI_TARGET_SPECIFIC_VARIADIC`, `FFI_EXTRA_CIF_FIELDS`.
- PowerPC-only pseudo-types:
  - `FFI_TYPE_UINT128`
  - `FFI_SYSV_TYPE_SMALL_STRUCT`
  - `FFI_V2_TYPE_VECTOR`
  - `FFI_V2_TYPE_VECTOR_HOMOG`
  - `FFI_V2_TYPE_FLOAT_HOMOG`
  - `FFI_V2_TYPE_DOUBLE_HOMOG`
  - `FFI_V2_TYPE_SMALL_STRUCT`
- `struct ffi_aix_trampoline_struct`: AIX/Darwin trampoline descriptor with code pointer, TOC, and static chain.

## Control flow
There is no executable control flow, but the preprocessor logic is important. The header first derives `POWERPC64`/`POWERPC_DARWIN64` from compiler-target macros, then selects the ABI enumeration shape based on AIX, Darwin, or generic Linux/SYSV builds. For generic PowerPC Linux, the low-level ABI values are intentionally bit-encoded so old compatibility ABI numbers remain usable for shared-library compatibility. Trampoline sizes vary by ELFv2, 64-bit Darwin, generic 64-bit, and 32-bit cases because each assembly trampoline format has different code/data needs.

## Dependencies
- Requires inclusion via `ffi.h` and relies on libffi global type constants such as `FFI_TYPE_POINTER` and `FFI_TYPE_LAST`.
- Consumed by PowerPC C backends (`ffi_sysv.c`) and assembly stubs (`sysv.S`, `ppc_closure.S`, `linux64*.S`).

## Integration points
- `ffi_abi` bits are read directly by `ffi_sysv.c` to translate float/long-double handling and struct-return policy.
- The pseudo-type numbering must stay synchronized with the jump tables in `ppc_closure.S` and `linux64_closure.S`; the header explicitly warns about this.
- `FFI_EXTRA_CIF_FIELDS unsigned nfixedargs` enables PowerPC-specific variadic bookkeeping in `ffi_cif`.
- `FFI_TRAMPOLINE_SIZE` drives closure object layout and the assembly offsets used to load closure fields.

## Risks
- Changing pseudo-type ordering or `FFI_PPC_TYPE_LAST` without updating assembly jump tables will corrupt closure return handling.
- The ABI enum mixes compatibility values and bitfields; accidental renumbering would be an ABI break.
- Trampoline-size mismatches would desynchronize closure field offsets from assembly code.

## Test/build signals
- Preprocessor branches show support for AIX, Darwin, 32-bit SYSV, 64-bit Linux ELFv1, and ELFv2.
- The compile-time `#error "You likely have a broken powerpc libffi"` is a guard that catches generic type-set drift against PowerPC-specific assumptions.
- Feature macros indicate that PowerPC supports closures and Go closures, but not the native raw API.
