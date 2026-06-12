# Research: sources/gcc/libffi/src/mips/ffitarget.h

## Purpose
Declares the MIPS libffi ABI surface, including ABI-family detection, per-ABI argument-slot widths, target-private flag encodings, complex/struct return codes, and closure-related CIF extensions.

## Important APIs/data structures
- ABI detection macros `FFI_MIPS_O32`, `FFI_MIPS_N32`, `FFI_SIZEOF_ARG`, and optional `FFI_SIZEOF_JAVA_RAW`.
- Hand-coded return/argument classification constants such as `FFI_ARGS_DD`, `FFI_TYPE_STRUCT_DD`, `FFI_TYPE_COMPLEX_LDLD`, and soft-float variants.
- Register aliases and load/store macro indirections for assembly builds.
- `ffi_arg` / `ffi_sarg`, `enum ffi_abi`, `FFI_EXTRA_CIF_FIELDS unsigned rstruct_flag; unsigned mips_nfixedargs`.
- Feature flags `FFI_CLOSURES`, `FFI_GO_CLOSURES`, `FFI_TRAMPOLINE_SIZE`.

## Control flow
The header has no runtime flow, but it heavily shapes both C and assembly paths. `ffi_prep_cif_machdep_int` and the assembly stubs encode and decode many of these constants directly.

## Dependencies
Included via `ffi.h`. It conditionally includes `sgidefs.h` on some systems and depends on `_MIPS_SIM` being defined correctly.

## Integration points
This header is the shared contract for `sources/gcc/libffi/src/mips/ffi.c`, `n32.S`, and `o32.S`. The extra CIF fields support MIPS-specific struct-return and variadic behavior.

## Risks
Many numeric constants are hand-expanded because of assembler limitations, so accidental edits are dangerous. ABI auto-detection is broad and platform-specific, making build portability sensitive to system headers and compiler defines.

## Test/build signals
Preprocessor errors catch unsupported or inconsistent ABI environments early. Runtime safety depends on comprehensive call/return tests because most constants are only validated indirectly.
