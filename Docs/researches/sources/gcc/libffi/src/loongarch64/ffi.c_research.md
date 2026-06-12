# Research: sources/gcc/libffi/src/loongarch64/ffi.c

## Purpose
Implements the LoongArch64 libffi backend. It classifies float-struct ABI cases, marshals arguments into integer/FP registers and stack slots, handles variadics, supports normal and Go closures, and optionally supports static executable trampolines.

## Important APIs/data structures
- `call_context`: saved image of FP argument/result registers plus ten integer slots used by assembly.
- `call_builder`: mutable state for register usage, stack consumption, and deferred struct-copy area placement.
- `float_struct_info`, `flatten_struct`, `struct_passed_as_elements`: classify aggregates that should travel as individual float/integer elements.
- `marshal_atom`, `marshal`, `unmarshal_atom`, `unmarshal`, `passed_by_ref`: core ABI packing/unpacking helpers.
- `ffi_call_int`, `ffi_call`, `ffi_call_go`: outbound call entry points.
- `ffi_prep_closure_loc`, `ffi_prep_go_closure`, `ffi_closure_inner`, `ffi_tramp_arch`: closure and trampoline support.

## Control flow
`ffi_prep_cif_machdep` stores the fixed-argument cutoff. `ffi_call_int` allocates one contiguous block holding stacked args, any hidden large return area, and the `call_context`, then walks arguments through `marshal`. Large structs are copied into a trailing by-value area and passed indirectly; small float-friendly structs may be split across FP and GP registers. After `ffi_call_asm` returns, `unmarshal` reconstructs non-by-reference results. Closure entry reverses the process: `ffi_closure_inner` rebuilds `avalue`, recovers hidden return pointers, invokes user code, and remarshal returns back into the saved register image.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `tramp.h`, `alloca`, and external assembly helpers `ffi_call_asm`, `ffi_closure_asm`, and `ffi_go_closure_asm`.

## Integration points
Closely paired with `sources/gcc/libffi/src/loongarch64/sysv.S` and `ffitarget.h`. Static trampoline support also integrates with libffi’s executable trampoline machinery through `ffi_tramp_is_present`, `ffi_tramp_set_parms`, and `ffi_tramp_arch`.

## Risks
The float-struct classification mirrors ABI wording and is easy to get wrong for nested or variadic cases. Return-by-reference decisions depend on size thresholds and must match assembly register usage exactly. Dynamic trampoline generation hardcodes instruction words, so ISA changes or executable-memory policy changes can break closures.

## Test/build signals
Unsupported ABIs return `FFI_BAD_ABI`; many impossible paths use `FFI_ASSERT`. Build requires LoongArch compiler/assembler support and, for static trampolines, the optional trampoline subsystem. Good runtime coverage must include LP64S/LP64F/LP64D behavior, float-struct passing, variadics, closures, and Go closures.
