# Research: sources/gcc/libffi/src/mips/ffi.c

## Purpose
Implements the full MIPS libffi backend across O32, N32, N64, and soft-float variants. It classifies ABI-visible argument and return register usage, marshals calls, builds trampolines, and decodes closure invocations for both classic and Go closures.

## Important APIs/data structures
- `ffi_prep_args(...)`: shared argument packer that adapts layout for O32 vs N32/N64, soft-float, hidden struct returns, and complex long double edge cases.
- `calc_n32_struct_flags*` and `calc_n32_return_struct_flags`: encode N32/N64 floating-aggregate and small-struct rules into bitfields.
- `ffi_prep_cif_machdep_int`, `ffi_prep_cif_machdep`, `ffi_prep_cif_machdep_var`: compute target-private flag words and fixed-argument counts.
- `ffi_call_int`, `ffi_call`, `ffi_call_go`: outbound call dispatch to `ffi_call_O32` or `ffi_call_N32`.
- `ffi_prep_closure_loc`, `ffi_closure_mips_inner_O32`, `ffi_closure_mips_inner_N32`, `ffi_prep_go_closure`: closure support.

## Control flow
Preparation starts in `ffi_prep_cif_machdep_int`, which encodes how the first argument registers are interpreted, how returns are materialized, whether a hidden struct-return pointer is needed, and how variadic fixed arguments affect FP register eligibility. `ffi_call_int` then prepares `extended_cif`, allocates temporary return storage for ABI corner cases, and calls the matching assembly stub. Closure entry reverses that ABI logic: the O32 and N32 helpers rebuild `avalue` from integer/FP register saves and stack slots, synthesize temporary storage for small values or partially register-passed structs, call the user callback, and return a compact type code for assembly result writeback.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `<sys/cachectl.h>`-style cache flush APIs or `__builtin___clear_cache`, and external assembly helpers `ffi_call_O32`, `ffi_call_N32`, `ffi_closure_O32`, `ffi_closure_N32`, and their Go variants.

## Integration points
This file is the central coordinator for `sources/gcc/libffi/src/mips/ffitarget.h`, `n32.S`, and `o32.S`. Its bitfield encodings must stay synchronized with the assembly dispatch logic and with the public ABI enum values.

## Risks
This is one of the densest libffi backends: it embeds ABI rules for multiple MIPS ABIs, soft-float vs hard-float, complex numbers, long double, small structs, and variadics. Many branches rely on historical compiler behavior rather than simple architectural rules. Any mismatch in the flag protocol or cache-flushed trampoline contents will break calls in architecture-specific ways.

## Test/build signals
There are many `FFI_ASSERT` and a few specialized copy-out paths for soft-float or undersized structs, which signals known ABI hazards. High-value testing must cover O32 and N32/N64, soft-float and hard-float, complex values, variadics, closures, and Go closures.
