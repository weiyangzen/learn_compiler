# Research: sources/gcc/libffi/src/powerpc/ffi_sysv.c

## Purpose
This file is the 32-bit PowerPC SYSV/libffi backend. It translates ABI flags into concrete argument/return marshalling rules, computes stack/register usage, prepares call frames for `sysv.S`, builds closure trampolines, and decodes closure invocation state back into `avalue` arrays.

## Important APIs/data structures
- `ffi_prep_types_sysv(ffi_abi abi)`: adjusts `ffi_type_longdouble` layout for ABI variants.
- `translate_float(int abi, int type)`: remaps float/double/long double to integer, double, uint128, or struct handling depending on soft-float and IBM/IEEE long-double mode.
- `ffi_prep_cif_sysv_core(ffi_cif *cif)`: computes PowerPC-specific flags and byte counts.
- `ffi_prep_cif_sysv(ffi_cif *cif)`: compatibility-ABI translator plus core setup.
- `ffi_prep_args_SYSV(extended_cif *ecif, unsigned *stack)`: writes the 32-bit SYSV call frame consumed by `ffi_call_SYSV`.
- `ffi_prep_closure_loc_sysv(...)`: emits or initializes closure trampolines.
- `ffi_closure_helper_SYSV(...)`: reconstructs argument pointers and reports the effective return type code to assembly.
- `flush_icache(...)`: local icache maintenance helper.
- Key backend flags come from `ffi_powerpc.h` and are stored in `cif->flags`.

## Control flow
`ffi_prep_cif_sysv_core` recomputes `cif->bytes` from scratch because the generic stack calculation is not valid for this ABI. It classifies the return type first: floating-point returns set FP flags, 64/128-bit integer-like returns set width flags, small struct returns may use `FLAG_RETURNS_SMST`, and larger struct returns consume a hidden pointer and set `FLAG_RETVAL_REFERENCE`. It then walks arguments, translating float-like types through `translate_float`, counting GPR/FPR usage, enforcing paired-register and alignment rules for 64-bit and 128-bit values, and reserving copy space for by-value structs that are actually passed by reference. Final flags encode whether FPRs are used, whether more than four GPR arguments are live, and whether copied-struct storage is needed.

`ffi_prep_args_SYSV` materializes the exact stack layout described in the file comment: saved backchain/LR area, GPR save area, optional FPR save area, copied-struct area, and overflow stack arguments. It writes a hidden return pointer when required, copies by-value struct arguments into the dedicated copy area, spills integers either into the register save area or overflow region, and keeps the ABI's alignment rules for 64-bit and 128-bit values.

`ffi_prep_cif_sysv` also translates old compatibility ABI numbers into the newer bit-encoded ABI form before delegating to the core routine.

For closures, `ffi_prep_closure_loc_sysv` either binds a static trampoline slot through `ffi_tramp_set_parms` or writes a small hand-coded trampoline that loads `ffi_closure_SYSV` and the closure context, then flushes the icache. `ffi_closure_helper_SYSV` is called by assembly after register saves. It advances over a hidden structure-return pointer when needed, reconstructs each `avalue[i]` from saved GPR/FPR/stack locations using ABI-aware alignment and endianness adjustments, and invokes the user callback. It returns either the translated primitive return type or a PowerPC-specific small-struct pseudo-type so `ppc_closure.S` can restore registers correctly.

## Dependencies
- Public/libffi headers: `ffi.h`.
- PowerPC support headers: `ffi_common.h`, `ffi_powerpc.h`.
- Trampoline support: `<tramp.h>`.
- Assembly partners: `sysv.S` and `ppc_closure.S`.

## Integration points
- `sysv.S` depends on the frame layout and flag bits established here.
- `ppc_closure.S` depends on the return-type codes returned by `ffi_closure_helper_SYSV`, including `FFI_SYSV_TYPE_SMALL_STRUCT` and `FFI_TYPE_UINT128`.
- The compatibility ABI translation path preserves old shared-library callers.
- Static trampolines rely on `internal.h` sizing constants and the trampoline helpers declared in `<tramp.h>`.

## Risks
- `translate_float` folds ABI policy into type numbers; mistakes here misclassify both calls and closures.
- Small-struct handling is split between C and assembly, with endian-sensitive cases in the assembly jump table.
- `cif->flags` is a compact contract with assembly. Any flag-bit change must remain synchronized with `sysv.S` and closure assembly.
- Struct arguments are copied into temporary storage to preserve by-value semantics; incorrect sizing or alignment would cause silent corruption.

## Test/build signals
- Conditional code covers soft-float, IBM versus IEEE long double, 128-bit long double, little/big-endian behavior, and static trampoline support.
- The explicit stack-layout comment and many `FFI_ASSERT` checks provide maintenance signals about the expected frame shape.
- Successful builds require matching declarations and flag definitions from `ffi_powerpc.h` plus closure symbol implementations in assembly.
