# Research: sources/gcc/libffi/src/sparc/ffi64.c

## Purpose
This file is the SPARC64/v9 libffi backend. It adds SPARC64-specific handling for floating-point-containing small structs, variadic named-versus-unnamed argument rules, large-struct by-reference passing, and v9 closure trampolines.

## Important APIs/data structures
- Struct/FP helpers:
  - `ffi_struct_float_mask`
  - `ffi_struct_float_merge`
  - `ffi_struct_float_copy`
- CIF setup:
  - `ffi_prep_cif_machdep_core`
  - `ffi_prep_cif_machdep`
  - `ffi_prep_cif_machdep_var`
- Argument builder: `ffi_prep_args_v9`
- Call entry: `ffi_call`, `ffi_call_go`
- Closure support:
  - `ffi_prep_closure_loc`
  - `ffi_prep_go_closure`
  - `ffi_closure_sparc_inner_v9`

## Control flow
`ffi_struct_float_mask` recursively flattens a struct or complex type into a packed representation where the low byte stores size and higher bits mark which 4-byte lanes are floating-point lanes. `ffi_struct_float_merge` and `ffi_struct_float_copy` then combine integer-register and floating-register representations of such aggregates.

`ffi_prep_cif_machdep_core` classifies returns. Small structs or complex values up to 32 bytes may return partly or wholly in registers; larger ones return indirectly via hidden memory. For small aggregates it computes `size_mask`, sets `SPARC_RET_STRUCT`, and opportunistically collapses all-integer or all-floating-point cases to direct `INT64`/`INT128` or `F_n` returns. Argument scanning similarly marks whether FP argument registers are needed and computes total stack bytes, treating structures larger than 16 bytes as by-reference.

`ffi_prep_cif_machdep` records all arguments as named by default; `ffi_prep_cif_machdep_var` stores the real `nfixedargs` for variadic calls.

`ffi_prep_args_v9` serializes each argument into 64-bit slots, with special treatment for large structs, alignment-sensitive long doubles and small aggregates, and FP arguments. `ffi_call_int` allocates extra hidden return storage when required and copies large struct arguments to local memory to preserve by-value semantics before invoking `ffi_call_v9`.

`ffi_prep_closure_loc` emits a compact trampoline that exploits the fact that the closure address equals the trampoline address, reducing metadata storage. `ffi_closure_sparc_inner_v9` reconstructs arguments from saved GPR and FPR windows, using `nfixedargs` to decide which arguments are still eligible for named-argument FP-register rules. For small FP-containing aggregates, it merges GPR and FPR views before calling the user callback, then returns the flags for assembly-based register restoration.

## Dependencies
- Public headers plus `stdlib.h`.
- Local `internal.h`.
- Assembly partner: `sparc/v9.S`.

## Integration points
- The struct-float helpers are called directly from `v9.S` for struct-return copying.
- `nfixedargs` from `ffitarget.h` participates in both call preparation and closure decoding.
- The trampoline layout is consumed by `ffi_closure_v9` and `ffi_go_closure_v9`.

## Risks
- The packed `size_mask` representation is compact but non-obvious; mistakes in mask arithmetic would affect mixed FP/integer aggregates specifically.
- Variadic named/unnamed distinctions alter whether FP registers are considered, so call and closure sides must stay synchronized.
- Large-struct copy semantics are split between C and assembly helper contracts.

## Test/build signals
- Separate fixed and variadic CIF entry points indicate variadic ABI coverage is essential on SPARC64.
- The backend explicitly supports Go closures and runtime trampoline emission.
- Mixed FP/integer struct tests are especially valuable because the backend has specialized support for them.
