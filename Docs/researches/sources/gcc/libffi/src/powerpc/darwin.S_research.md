# Research: sources/gcc/libffi/src/powerpc/darwin.S

## Purpose
This file is the Darwin PowerPC low-level call stub. It allocates the synthetic call frame, invokes `_ffi_prep_args`, reloads GPR/FPR arguments, performs the target call, and stores return values back to memory according to Darwin-specific flags and struct rules.

## Important APIs/Data Structures
- `_ffi_call_DARWIN`
- Placeholder `_ffi_call_AIX`
- Embedded EH support labels for Darwin unwinding

## Control Flow
`_ffi_call_DARWIN` saves LR and working registers, allocates the outgoing frame by subtracting `bytes`, saves the return-type pointer in the parent frame, and calls `_ffi_prep_args`. After reloading the prepared GPR/FPR argument images, it calls the target function and branches into return handling driven by condition-register projections of the flag bits. For Darwin64 struct returns it may spill GPR return registers, memcpy the raw struct bytes into the destination, and optionally rematerialize floating-point members via `_darwin64_struct_floats_to_mem`.

## Dependencies
- Includes `fficonfig.h` and `ffi.h`.
- Calls `_ffi_prep_args`, `_darwin64_struct_floats_to_mem`, and the user target function.
- Shares flag definitions with `ffi_darwin.c`.

## Integration Points
- Used by `ffi_call` in `ffi_darwin.c` when `cif->abi == FFI_DARWIN`.
- Its frame layout and saved areas are mirrored by the closure assembly/helper comments in the C file.

## Risks
- Darwin64 struct-return rematerialization is complex because returned values can occupy mixed GPR/FPR register sets.
- The stub depends on the return-type pointer saved before frame allocation to later interpret struct size.
- Placeholder `_ffi_call_AIX` exists only to satisfy symbol expectations on non-AIX builds; accidental use would be incorrect.

## Test/Build Signals
- Return-path coverage must include scalar, FP, by-reference struct, small-struct, and Darwin64 embedded-float struct cases.
- EH labels indicate integration with stack unwinding/debug info, not just raw calling behavior.
