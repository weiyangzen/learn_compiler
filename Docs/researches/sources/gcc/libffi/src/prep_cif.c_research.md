# Research: sources/gcc/libffi/src/prep_cif.c

## Purpose
This file implements libffi's machine-independent CIF preparation path. It validates ABI selections, initializes aggregate `ffi_type` layouts on demand, computes default stack-space requirements for targets that do not override that logic, and dispatches to target-specific `ffi_prep_cif_machdep` or `ffi_prep_cif_machdep_var`.

## Important APIs/data structures
- `initialize_aggregate(ffi_type *arg, size_t *offsets)`: recursively computes struct/aggregate size, alignment, and optional field offsets.
- `ffi_prep_cif_core(...)`: common entry used by both fixed and variadic CIF setup.
- `ffi_prep_cif(...)`: public fixed-arity setup wrapper.
- `ffi_prep_cif_var(...)`: public variadic setup wrapper with post-checks that reject ABI-illegal promoted arguments.
- `ffi_prep_closure(...)`: generic wrapper around `ffi_prep_closure_loc`.
- `ffi_get_struct_offsets(...)`: utility that exposes aggregate offset calculation.
- Key data structures: `ffi_cif`, `ffi_type`, and target macros such as `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION`, `FFI_TARGET_SPECIFIC_VARIADIC`, and `FFI_AGGREGATE_ALIGNMENT`.

## Control flow
`ffi_prep_cif_core` first validates ABI bounds and variadic invariants, writes the core `ffi_cif` fields, and conditionally calls `ffi_prep_types` for long-double ABI variants. It lazily initializes the return type and every argument aggregate whose `size` is still zero, applying `FFI_ASSERT_VALID_TYPE` after initialization. If the target does not own stack-space computation, it accumulates `cif->bytes`, including hidden struct-return pointers and target-specific register/stack split constraints for TILE and XTENSA. Finally it dispatches to the target hook, or to the target variadic hook when `FFI_TARGET_SPECIFIC_VARIADIC` is defined and the call is variadic.

`initialize_aggregate` walks `ffi_type->elements`, aligns each field, records offsets when requested, extends the aggregate size by the field size, tracks the maximum alignment, and adds tail padding at the end. That tail padding is explicitly called out as necessary for ABIs that right-justify small structs in registers and for nested-struct layout correctness.

`ffi_prep_cif_var` reuses `ffi_prep_cif_core` and then enforces default-promotion style restrictions for variadic trailing arguments: raw `float` and integer-like values smaller than `int` are rejected unless they are wrapped in struct/complex types.

## Dependencies
- Public/libffi headers: `ffi.h`, `ffi_common.h`.
- Standard library: `stdlib.h` for `abort`.
- Target hooks and macros supplied by per-architecture `ffitarget.h`/backend files.

## Integration points
- Every architecture-specific backend consumes the `ffi_cif` populated here.
- Aggregate layouts computed here feed backend argument marshalling and closure unmarshalling.
- `ffi_prep_closure` is the common convenience layer above backend-specific `ffi_prep_closure_loc`.
- `ffi_get_struct_offsets` is a public helper for external callers that need ABI-consistent struct field offsets.

## Risks
- Incorrect or incomplete `ffi_type` graphs propagate into all backends; this file only detects null/malformed aggregate element lists and type-range errors.
- Stack byte computation is skipped entirely when the target defines `FFI_TARGET_SPECIFIC_STACK_SPACE_ALLOCATION`, so backend correctness depends on those files staying in sync with the generic assumptions here.
- Variadic rejection rules are conservative and ABI-sensitive; changing them can silently break calling conventions for promoted arguments.

## Test/build signals
- Conditional paths show explicit support for long-double ABI variants, variadic backends, closures, and target-owned stack allocation.
- The file is build-critical for all backends because every `ffi_prep_cif*` public API funnels through it unless a target overrides at the CRIS exception point.
- Assertions and `FFI_BAD_ABI`/`FFI_BAD_TYPEDEF`/`FFI_BAD_ARGTYPE` returns are the main built-in validation signals.
