# Research: sources/gcc/gcc/fortran/intrinsic.h

## Purpose
`intrinsic.h` is the public declaration surface for gfortran intrinsic semantic handling. It does not implement behavior itself; instead it enumerates the check, simplification, and resolution entry points that other front-end code can call and that `intrinsic.cc` can register into its intrinsic tables. In practice, this header defines the contract between the intrinsic registry and the per-intrinsic implementations spread across the front end.

## Important APIs/data structures
- Sentinel/global state:
  - `extern gfc_expr gfc_bad_expr;` is the distinguished expression value used to signal simplification failure.
  - `MAX_INTRINSIC_ARGS` is set to `6`, documenting the current maximum fixed positional arity expected by the intrinsic interface machinery.
  - `gfc_current_intrinsic`, `gfc_current_intrinsic_arg[]`, and `gfc_current_intrinsic_where` expose the active intrinsic-call context for diagnostics.
- Check API families:
  - Hundreds of `gfc_check_*` declarations validate actual arguments for intrinsic functions and subroutines.
  - Most checks are fixed-arity over `gfc_expr *`, while variadic-style families such as `gfc_check_findloc`, `gfc_check_min_max`, `gfc_check_product_sum`, `gfc_check_this_image`, and `gfc_check_transf_bit_intrins` consume `gfc_actual_arglist *`.
  - The split between function checks and subroutine checks is explicit in the header, which mirrors the distinction maintained by the intrinsic registry.
- Simplification API families:
  - `gfc_simplify_*` declarations describe compile-time constant folding for intrinsic references.
  - The return type is consistently `gfc_expr *`, enabling a folded replacement expression or the `gfc_bad_expr` failure path.
  - `gfc_convert_constant` and `gfc_convert_char_constant` provide the specialized constant-conversion hooks used by generated conversion intrinsics.
- Resolution API families:
  - `gfc_resolve_*` functions for expressions operate on `gfc_expr *` plus actual arguments and finalize result type/rank/libcall identity for intrinsic functions.
  - `gfc_resolve_*` functions for statements operate on `gfc_code *` and resolve intrinsic subroutine calls.
- Exposed data-structure pattern:
  - The header does not define intrinsic registry structs itself; instead it exposes operations over opaque compiler-core types such as `gfc_expr`, `gfc_code`, `gfc_typespec`, `gfc_actual_arglist`, `gfc_intrinsic_arg`, and `locus`, which are defined in the wider front end.

## Control flow
The header’s control-flow role is indirect but important. Semantic resolution starts elsewhere with an intrinsic lookup, then dispatches through one of the declared `gfc_check_*` routines to validate arguments. If the call is constant-foldable, the matching `gfc_simplify_*` routine can replace the AST node. Finally, a `gfc_resolve_*` routine annotates the expression or statement with result typing, rank, purity, and resolved runtime symbol information.

Because the declarations are grouped by phase, the header effectively documents the intrinsic pipeline:
1. check the call shape and type constraints,
2. simplify when possible,
3. resolve remaining semantics for code generation.

The globals at the end support that pipeline by giving checker code access to the current intrinsic name, formal argument descriptors, and source location without forcing every helper to thread that context explicitly.

## Dependencies
- This header depends on core front-end types already being available before inclusion, especially `gfc_expr`, `gfc_code`, `gfc_actual_arglist`, `gfc_intrinsic_arg`, `gfc_typespec`, `bt`, and `locus`.
- It is paired tightly with `intrinsic.cc`, which consumes these declarations to populate `gfc_intrinsic_sym` entries and dispatch through function-pointer unions.
- It also depends conceptually on the separate implementation files that define the declared `gfc_check_*`, `gfc_simplify_*`, and `gfc_resolve_*` routines; the header is only the contract layer.

## Integration points
- `intrinsic.cc` is the main integration consumer: it binds these prototypes into the intrinsic registry via `add_sym_*` helpers and later dispatches through them during function/subroutine matching.
- Any front-end component that needs direct intrinsic folding or semantic resolution can include this header and call the declared routines without depending on the registry internals.
- The explicit declaration of conversion simplifiers (`gfc_convert_constant`, `gfc_convert_char_constant`) connects this header to general type-conversion logic, not only ordinary intrinsic-call resolution.
- The exported context globals let diagnostics from deep checker code report errors against the correct intrinsic name and source location.

## Risks
- The header is broad and manually curated. Adding or renaming intrinsic implementations requires synchronized updates here and in the registry code, or the build will fail from missing declarations or callback mismatches.
- Fixed-arity declarations mirror the union-based callback dispatch in the registry. If a new intrinsic exceeds the assumed arity model, the header contract and the dispatcher both need coordinated extension.
- Since this file exports a large number of nearly uniform prototypes, copy-paste drift is a realistic maintenance risk: a wrong signature can compile in some translation units but break registration or call dispatch elsewhere.
- The context globals are convenient but implicitly shared state; checker code relying on them must be invoked only inside the intrinsic-resolution path that initializes them correctly.

## Test/build signals
- The strongest build signal is compile-time: because this header is purely declarative, signature inconsistencies against implementations or registry callback wrappers should surface during front-end compilation.
- The grouping of declarations into check/simplify/resolve families is a useful review signal: when a new intrinsic is introduced, reviewers should confirm all required phases are present or intentionally absent.
- No tests are embedded here. Practical validation comes from intrinsic semantic tests that exercise argument rejection, constant folding, and resolved-call behavior for the declared APIs.
- I did not run any build or test commands for this task, so the report’s signals are inferred from the header’s role and structure only.
