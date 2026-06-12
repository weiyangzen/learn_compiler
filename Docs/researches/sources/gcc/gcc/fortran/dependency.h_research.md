# Research: sources/gcc/gcc/fortran/dependency.h

## Purpose

`dependency.h` is the public declaration point for GNU Fortran dependency-analysis helpers implemented primarily in `dependency.cc`. It exposes the small enum needed by callers and the functions used by parsing, resolution, OpenMP handling, scalarization, and code generation to reason about expression equality, overlap, temporaries, and argument interference.

## Important APIs and Data Structures

- `enum gfc_dep_check` controls how function-call argument dependency checks treat elemental procedure cases:
  - `NOT_ELEMENTAL` requests normal dependency checking.
  - `ELEM_CHECK_VARIABLE` checks whether variables overlap for elemental contexts.
  - `ELEM_DONT_CHECK_VARIABLE` avoids hard dependency treatment for direct variable overlap unless the variable is used inside an expression, while still allowing warnings.
- `gfc_ref_needs_temporary_p(gfc_ref *)` reports reference shapes that require temporary arrays, especially vector subscripts and substrings of array elements.
- `gfc_full_array_ref_p(gfc_ref *, bool *)` identifies full-array references and can optionally report contiguity.
- `gfc_get_noncopying_intrinsic_argument(gfc_expr *)` returns the array argument whose storage can be reused for supported non-copying intrinsics.
- `gfc_check_fncall_dependency(gfc_expr *, sym_intent, gfc_symbol *, gfc_actual_arglist *, gfc_dep_check)` checks actual argument interference for procedure calls.
- `gfc_check_dependency(gfc_expr *, gfc_expr *, bool)` checks whether a variable expression and another expression may depend on the same storage.
- `gfc_expr_is_one(gfc_expr *, int)` tests for integer constant one with an indeterminate fallback value.
- `gfc_dep_resolver(gfc_ref *, gfc_ref *, gfc_reverse *, bool identical = false)` resolves overlap in two reference chains and can update scalarizer reversal state.
- `gfc_are_equivalenced_arrays(gfc_expr *, gfc_expr *)` checks storage association through `EQUIVALENCE`.
- `gfc_omp_expr_prefix_same(gfc_expr *, gfc_expr *)` checks strict OpenMP expression-prefix sameness.
- `gfc_contains_implied_index_p(gfc_expr *)` scans for implied-do index references.
- `gfc_discard_nops(gfc_expr *)` strips expression no-ops used by comparison logic.
- `gfc_function_dependency(gfc_symbol *, gfc_symbol *)` checks whether a symbol depends on an old-style function result.

The header refers to front-end data types declared by `gfortran.h`, including `gfc_ref`, `gfc_expr`, `gfc_symbol`, `gfc_actual_arglist`, `gfc_reverse`, and `sym_intent`.

## Control Flow

This header does not implement control flow itself. Its role in control flow is contractual: callers include it to select the right dependency query for their stage. Expression users call `gfc_check_dependency`; array-reference users call `gfc_dep_resolver`; procedure-call users call `gfc_check_fncall_dependency`; whole-array and temporary decisions use `gfc_full_array_ref_p`, `gfc_ref_needs_temporary_p`, and `gfc_get_noncopying_intrinsic_argument`.

The default argument on `gfc_dep_resolver` makes most callers use non-identical-overlap semantics by default, while specialized callers can pass `identical = true` when exact overlap must still be treated as a dependency.

## Dependencies

The header assumes the including translation unit has already included the Fortran front-end type declarations from `gfortran.h` or equivalent declarations. It does not include any files directly and therefore depends on include ordering in the Fortran front-end.

The exported functions are implemented in `dependency.cc`; callers elsewhere must link against that object. Several prototypes use enums and structs defined outside this header, so changes to `gfortran.h` types can affect this interface.

## Integration Points

- Array lowering and scalarizer code use `gfc_dep_resolver`, `gfc_full_array_ref_p`, and `gfc_ref_needs_temporary_p` to pick loop direction and temporary materialization.
- Resolution and semantic checks use `gfc_check_dependency` and `gfc_check_fncall_dependency` when validating or transforming assignments and procedure actual arguments.
- OpenMP-specific analysis uses `gfc_omp_expr_prefix_same`.
- Function-result dependency ordering uses `gfc_function_dependency`.
- Intrinsic handling integrates through `gfc_get_noncopying_intrinsic_argument`, allowing selected intrinsics to reuse argument storage instead of forcing a new array result.

## Risks

- Because this header omits includes and relies on predeclared front-end types, it is sensitive to include order.
- Signature changes require synchronized updates in all callers and in `dependency.cc`; mismatches may surface as compile failures across many Fortran front-end files.
- The `gfc_dep_check` enum values encode behavioral policy, not just labels. Reordering or repurposing values can subtly change how elemental actual-argument overlap is handled.
- The default parameter on `gfc_dep_resolver` is C++-only interface behavior; declarations elsewhere must not introduce a conflicting default.

## Test and Build Signals

- Build signal: a full Fortran front-end build should catch missing type declarations, signature mismatches, and default-argument conflicts.
- Behavior signal: tests for array assignment overlap, elemental argument aliasing, full-array section detection, and OpenMP map-prefix matching indirectly validate that callers and implementations still agree on these APIs.
- Header hygiene signal: compiling translation units that include `dependency.h` after `gfortran.h` should succeed without introducing standalone include assumptions that are not present in the existing file.
