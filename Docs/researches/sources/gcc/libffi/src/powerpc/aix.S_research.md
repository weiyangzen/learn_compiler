# Research: sources/gcc/libffi/src/powerpc/aix.S

## Purpose
This assembly file implements AIX PowerPC low-level call stubs for normal FFI calls and Go closures, in both 32-bit and 64-bit modes, while also providing placeholder Darwin symbols on AIX builds.

## Important APIs/Data Structures
- `ffi_call_AIX` / `.ffi_call_AIX`
- `ffi_call_go_AIX` / `.ffi_call_go_AIX`
- Placeholder `ffi_call_DARWIN`
- AIX descriptor sections (`[DS]`) and procedure sections (`[PR]`)

## Control Flow
Both `ffi_call_AIX` and `ffi_call_go_AIX` save working registers, allocate the outgoing frame according to `bytes`, call `.ffi_prep_args`, set condition-register bits from `flags`, load GPR and optional FPR argument images from the prepared frame, and branch through the function descriptor. On return, the stubs use flag bits to decide whether to store nothing, store floating-point results from `f1/f2`, store a single word, or store a doubleword pair.

## Dependencies
- Uses AIX TOC/function-descriptor conventions.
- Calls external `.ffi_prep_args`.
- Cooperates with `ffi_darwin.c` for flag meanings and frame layout.

## Integration Points
- Called from `ffi_call` / `ffi_call_go` in `ffi_darwin.c` when `cif->abi == FFI_AIX`.
- Consumes the same flag bits described in `ffi_powerpc.h` and laid out by `ffi_prep_cif_machdep`.

## Risks
- Descriptor-based calling is easy to break because code pointer, TOC, and auxiliary words must be loaded correctly.
- 32-bit and 64-bit variants coexist in one file, increasing maintenance risk.
- The same frame image must satisfy both GPR and FPR reload semantics.

## Test/Build Signals
- Separate exported entry points for standard and Go closure paths indicate multiple runtime entry contracts to test.
- AIX-specific builds should verify scalar, FP, and structure-return scenarios across both bitness modes.
