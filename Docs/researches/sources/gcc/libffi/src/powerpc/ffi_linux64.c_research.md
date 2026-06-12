# Research: sources/gcc/libffi/src/powerpc/ffi_linux64.c

## Purpose
This file implements the PowerPC64 Linux backend for `libffi`, including ELFv1/ELFv2 ABI handling, long-double mode selection, homogeneous aggregate discovery, outbound argument packing, closure decoding, and closure trampoline generation.

## Important APIs/Data Structures
- `ffi_prep_types_linux64(ffi_abi abi)`: adjusts `ffi_type_longdouble` size/alignment by ABI mode.
- `discover_homogeneous_aggregate(...)`: classifies homogeneous FP/vector aggregates and counts elements.
- `ffi_prep_cif_linux64`, `ffi_prep_cif_linux64_var`, and internal `ffi_prep_cif_linux64_core`.
- `ffi_prep_args64(extended_cif *ecif, unsigned long *stack)`: packs GPR/FPR/vector arguments and parameter save areas.
- `ffi_prep_closure_loc_linux64(...)`: writes or initializes a closure trampoline.
- `ffi_closure_helper_LINUX64(...)`: reconstructs closure arguments from GPR/FPR/vector save areas and returns an assembly-facing type code.

## Control Flow
The backend begins by validating ABI flags for 64-bit, IBM extended, or IEEE128 long double modes. `ffi_prep_cif_linux64_core` then recomputes `cif->bytes` from scratch, decides return conventions, and counts GPR/FPR/vector argument pressure to decide whether a parameter save area is required. `ffi_prep_args64` uses those flags to serialize arguments across the register image, optional FPR block, optional vector block, and spill area, including special handling for homogeneous aggregates and ABI compatibility mode. Closures reverse that process in `ffi_closure_helper_LINUX64`, reconstructing by-reference struct returns, homogeneous aggregates, and mixed register/stack long doubles before invoking the user callback and returning a compact type code for the assembly epilogue.

## Dependencies
- `ffi.h`, `ffi_common.h`, `ffi_powerpc.h`, `<tramp.h>`.
- PowerPC64 assembly closure/call stubs such as `ffi_call_LINUX64` and `ffi_closure_LINUX64`.
- Optional static trampoline helpers from the trampoline subsystem.

## Integration Points
- `ffi_powerpc.h` flag bits are shared with assembly.
- ELFv1 vs ELFv2 differences affect trampoline encoding, parameter save areas, and homogeneous aggregate limits.
- Closure trampoline setup may use either pre-mapped static trampolines or generated machine code.

## Risks
- This is one of the most ABI-dense files in the subset: long-double modes, vector registers, ELF versioning, and homogeneous aggregate rules interact heavily.
- A small mismatch between flag computation and assembly condition-register tests breaks call or return paths.
- Compatibility handling for older callers (`FFI_COMPAT_LINUX64`) means structure layout of `ffi_cif` cannot be assumed uniformly.

## Test/Build Signals
- The presence of `FFI_BAD_ABI` checks for long-double/vector combinations shows configuration validation is part of runtime behavior.
- Correctness requires tests for ELFv1 and ELFv2 style returns, homogeneous aggregates, vector/IEEE128 cases, and variadic calls.
- Trampoline cache flushing is explicit in generated-code mode, so closure execution tests matter.
