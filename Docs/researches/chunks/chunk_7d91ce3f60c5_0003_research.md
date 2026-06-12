# Chunk Research: chunk_7d91ce3f60c5_0003

Source path: `sources/gcc/gcc/fortran/resolve.cc`
Line range: 18208-20697

## Scope

This chunk covers the tail of namelist validation, symbol resolution, DATA statement resolution, purity query helpers, unused-label warnings, EQUIVALENCE checks, function and ENTRY type finalization, user-defined operator interface checks, namespace-wide type resolution, recursive code resolution, and the public `gfc_resolve` entry point. It is one of the central orchestration sections of the Fortran resolver: it turns partially parsed namespace/symbol state into typed, constraint-checked program units, then resolves executable code.

## APIs And Responsibilities

- `resolve_fl_parameter` validates PARAMETER symbols: constant/nondeferred array shape, deferred type parameter requirements, consistency with later `IMPLICIT` typing, derived type value compatibility, disallowing CLASS parameters, and constant expression checks for array constructor initializers.
- `resolve_pdt` checks parameterized derived type actual parameters on derived or CLASS entities. It verifies deferred LEN parameter ownership by POINTER/ALLOCATABLE, rejects automatic saved/module/main-program objects with nonconstant LEN expressions, and requires assumed type parameters to appear only on dummy, SELECT TYPE temporary, or associate variables.
- `resolve_symbol_array_spec` is a small state-management wrapper around `gfc_resolve_array_spec`. It temporarily switches `gfc_current_ns` to the symbol's specification namespace and marks the resolver as evaluating a specification expression for that symbol.
- `resolve_symbol` is the dominant helper in this chunk. It normalizes unknown symbol flavor, redirects local symtrees to inherited generic/procedure interfaces when appropriate, resolves intrinsic/procedure/associate/derived/struct/union specifics, assigns default types, copies module procedure result type and array metadata, validates array specs and many Fortran constraints, dispatches flavor-specific resolution helpers, resolves formal namespaces, enforces OpenMP/OpenACC storage restrictions, applies default initialization, checks used type specs, and finally calls `resolve_pdt` for PDT instances.
- `gfc_resolve_symbol` exposes `resolve_symbol` as a public wrapper.
- `next_data_value`, `check_data_variable`, `traverse_data_list`, `traverse_data_var`, `resolve_data_variables`, and `resolve_data` implement DATA statement resolution. They resolve variables and iterators once, walk implied-DO lists, match repeated DATA values against scalar/array targets, check assignment compatibility, and materialize initial values via `gfc_assign_data_value`.
- `gfc_impure_variable`, `gfc_pure`, `gfc_implicit_pure`, `gfc_unset_implicit_pure`, and `gfc_elemental` are exported query/update helpers for procedure purity and elemental state.
- `warn_unused_fortran_label` recursively walks the label tree and emits `-Wunused-label` diagnostics for labels that are defined but unused or unusable as targets.
- `sequence_type`, `resolve_equivalence_derived`, and `resolve_equivalence` classify sequence-compatible types and enforce EQUIVALENCE constraints not already handled in `symbol.cc`.
- `flag_fn_result_spec` marks PARAMETER symbols referenced in character length expressions of function results so module/use-associated/interface cases are preserved for translation.
- `resolve_fntype` finalizes function and ENTRY result typing, including implicit type diagnostics, public function/private derived type standard diagnostics, and function-result character length traversal.
- `check_uop_procedure` and `gfc_resolve_uops` validate user-defined operator interfaces: the implementation must be a function with one or two nonoptional `INTENT(IN)` dummy arguments and no assumed character length result.
- `resolve_types` performs the namespace-level type pass. It resolves entries, common blocks, contained function declarations, BIND(C) derived types, character lengths, symbols, function result types, contained namespaces, interfaces, initialization values, DATA statements, binding labels, EQUIVALENCE sets, user operators, DTIO procedures, and OpenMP/OpenACC declarations.
- `resolve_codes` performs the namespace-level executable-code pass. It recurses into contained namespaces, resets control-flow resolver state, initializes label bitmap storage, resolves OpenACC/OpenMP declarations/local allocation state, and calls `gfc_resolve_code`.
- `gfc_resolve` is the public resolver entry point for a namespace. It guards against repeated resolution, saves/restores global resolver and OpenMP state, runs `resolve_types`, resets component assignment tracking, runs `resolve_codes`, resolves OpenMP assumptions, marks the namespace resolved, and invokes later passes with `gfc_run_passes`.

## Control Flow

The chunk begins inside `resolve_fl_namelist`, rejecting namelist members whose derived types have private components or whose names resolve to module/internal procedures in the namelist namespace. From there, `resolve_symbol` becomes the main per-symbol path invoked by `gfc_traverse_ns` during `resolve_types`.

`resolve_symbol` is guarded by `sym->resolve_symbol_called` and returns early for artificial or unlimited polymorphic symbols. Unknown-flavor symbols are classified as variables or procedures unless they can be replaced with an inherited generic/procedure symbol from a parent namespace. The function then runs early special cases for external functions, procedure interfaces, PROTECTED conflicts, finalizable variables, derived/struct/union type definitions, intrinsics, associate names, and default typing.

Array and attribute validation in `resolve_symbol` proceeds after default typing and CLASS metadata selection. The control flow checks CONTIGUOUS legality, assumed-size/shape/rank dummy restrictions, OPTIONAL/INTENT/VALUE dummy requirements, VALUE character length constraints, generic derived type resolution, NO_ARG_CHECK normalization to TYPE(*) with assumed-size array spec, assumed-type restrictions, BIND(C) module/common and interoperability rules, undefined derived types, public entities of private types, LOCK_TYPE/EVENT_TYPE coarray constraints, assumed-size INTENT(OUT) default initialization constraints, coarray result/component constraints, coarray storage rules, BIND(C) coarray dummy restrictions, and LOGICAL BIND(C) GNU-extension diagnostics.

After the generic checks, `resolve_symbol` dispatches on `sym->attr.flavor` to `resolve_fl_variable`, `resolve_fl_procedure`, `resolve_fl_namelist`, or `resolve_fl_parameter`. It then resolves the symbol array spec, recursively resolves a separate formal namespace when needed, reconstructs `formal_ns` from formal arguments if missing, checks THREADPRIVATE/GROUPPRIVATE/DECLARE TARGET storage rules, applies default initialization to eligible derived and CLASS objects/results, checks the used type spec, and resolves PDT parameter lists.

DATA resolution is a two-stage traversal. `resolve_data_variables` resolves each variable expression or implied-DO iterator/list first. `resolve_data` initializes the static `values` cursor to the DATA value list and calls `traverse_data_var`. `check_data_variable` resolves a single DATA target, unwraps CAF_GET, rejects nonvariables, illegal BLOCK DATA targets, undeclared whole arrays, coindexed targets, invalid pointer/allocatable component targets, nonconstant character length, and nonconstant array sections. It then computes target size/offset, consumes repeated values through `next_data_value`, checks assignment compatibility, and calls `gfc_assign_data_value` either once per element or as a range for full arrays.

EQUIVALENCE resolution rewrites ambiguous character substring references before expression resolution, tracks whether all objects consistently have PROTECTED, rejects COMMON members in pure procedures, named constants, invalid derived types, incompatible sequence categories, automatic arrays, structure components, and zero-length substrings. It records the previous object's type to enforce pairwise compatibility against the next object in the equivalence chain.

Namespace type resolution in `resolve_types` is ordered to make later checks see earlier state: implicit default types, entries, common blocks, contained function declarations, formal arguments for interface bodies, BIND(C) derived types, character lengths, symbols, function result types, contained namespaces, interfaces, initialization values, SAVE-all propagation, DATA values, binding labels, EQUIVALENCE, labels, user operators, DTIO, and OpenMP/OpenACC declaration checks. `resolve_codes` then handles contained executable code before the current namespace body and uses a fresh `labels_obstack` for code-label resolution.

## State And Data

- `gfc_current_ns` is repeatedly saved and restored by `resolve_symbol_array_spec`, `resolve_types`, `resolve_codes`, and `gfc_resolve`. Many checks implicitly depend on this global namespace.
- `specification_expr` and `specification_expr_symbol` are global resolver flags temporarily set while resolving a symbol's array spec.
- `sym->resolve_symbol_called` prevents repeated or recursive symbol resolution.
- `sym->attr`, `sym->ts`, `sym->as`, `sym->result`, `sym->formal`, `sym->formal_ns`, `sym->param_list`, `sym->value`, and namespace pointers are heavily read and sometimes mutated by `resolve_symbol`.
- CLASS symbols are normalized through `CLASS_DATA(sym)` into local `class_attr` and `as` views for many array/coarray checks.
- The static `values` structure holds DATA statement traversal state: current `gfc_data_value *vnode` and remaining repeat count `left`.
- `iter_stack` is used by DATA implied-DO traversal and reset around DATA/formalization phases.
- GMP `mpz_t` values are used for DATA repeat counts, section offsets, section indices, trip counts, and target sizes.
- `ns->types_resolved` and `ns->resolved` guard type and full resolution respectively. `gfc_resolve` temporarily sets `ns->resolved = -1` while work is in progress and later sets it to `1`.
- `forall_flag`, `gfc_do_concurrent_flag`, `component_assignment_level`, `cs_base`, `current_entry_id`, and `labels_obstack` are global resolver state reset at specific phase boundaries.
- OpenMP resolver state is saved and cleared with `gfc_omp_save_and_clear_state` for non-construct namespaces, then restored after passes run.

## Dependencies

This chunk depends on earlier resolver helpers in the same file, including `resolve_fl_variable`, `resolve_fl_procedure`, `resolve_fl_namelist`, `resolve_fl_derived`, `resolve_fl_struct`, `resolve_procedure_interface`, `resolve_assoc_var`, `apply_default_init`, `resolve_entries`, `resolve_common_vars`, `resolve_common_blocks`, `resolve_contained_functions`, `resolve_values`, and `resolve_charlen`.

It relies on symbol/type utilities from the Fortran frontend such as `gfc_set_default_type`, `gfc_get_default_type`, `gfc_compare_types`, `gfc_find_symbol`, `gfc_find_symtree`, `gfc_release_symbol`, `gfc_find_dt_in_generic`, `gfc_check_symbol_access`, `gfc_resolve_intrinsic`, `gfc_resolve_array_spec`, `gfc_resolve_expr`, `gfc_resolve_iterator`, `gfc_simplify_expr`, `gfc_traverse_ns`, and `gfc_traverse_expr`.

Interoperability and standard checks depend on `verify_bind_c_sym`, `verify_bind_c_derived_type`, `verify_com_block_vars_c_interop`, `resolve_bind_c_derived_types`, `resolve_typespec_used`, `gfc_notify_std`, `gfc_logical_kinds`, intrinsic module IDs for `LOCK_TYPE` and `EVENT_TYPE`, and ISO C type metadata.

DATA and EQUIVALENCE paths depend on expression/ref helpers such as `gfc_is_coindexed`, `gfc_array_size`, `gfc_get_section_index`, `gfc_advance_section`, `gfc_check_assign`, `gfc_assign_data_value`, `gfc_formalize_init_value`, `gfc_get_int_expr`, `gfc_copy_expr`, `gfc_free_expr`, `compare_bound`, `is_non_constant_shape_array`, `sequence_type`, and `gfc_has_default_initializer`.

Namespace orchestration depends on interface, binding, OpenMP/OpenACC, and pass-manager helpers: `gfc_check_interfaces`, `gfc_save_all`, `gfc_verify_binding_labels`, `gfc_verify_DTIO_procedures`, `gfc_resolve_omp_declare`, `gfc_resolve_omp_udrs`, `gfc_resolve_omp_udms`, `gfc_resolve_oacc_declare`, `gfc_resolve_oacc_routines`, `gfc_resolve_omp_local_vars`, `gfc_resolve_omp_allocate`, `gfc_resolve_code`, `gfc_resolve_omp_assumptions`, and `gfc_run_passes`.

## Risks And Edge Cases

- `resolve_symbol` mixes normalization, semantic validation, recursive result resolution, and mutation of symbol/type metadata. Changes to its ordering can easily expose partially typed symbols to later checks or suppress diagnostics by returning early.
- The inherited-interface replacement path releases the local symbol and rewires the current symtree to a parent symbol. Callers must not retain stale `sym` assumptions after that return.
- Several checks assume non-null namespace procedure symbols, array specs, CLASS data, or derived type pointers after earlier guards. Moving guards or broadening accepted symbol states could introduce null dereferences.
- The BIND(C) derived-type undefined diagnostic attempts to print `sym->ts.u.derived->name` after assigning `sym->ts.u.derived = gfc_find_dt_in_generic(...)` and checking for null. The apparent null dereference is likely protected by upstream invariants or dead in practice, but it is a fragile local pattern.
- NO_ARG_CHECK mutates the symbol to `BT_ASSUMED` and replaces `sym->as` with a new assumed-size rank-1 array spec. Any earlier array metadata on such a symbol is intentionally discarded; future callers must expect this rewrite.
- Default initialization is applied late and depends on subtle attribute combinations: referenced status, save/dummy/pointer/common/use association, function/result state, allocatable or pointer components, interface body state, and CLASS data attributes.
- DATA statement handling uses one static `values` cursor and global `iter_stack`, so the traversal is not reentrant. It depends on resolving DATA lists serially within one namespace.
- `check_data_variable` initializes `size` only along successful scalar/array paths but clears it unconditionally at normal exit. Current error paths return before the final clear only where `size` was not initialized or clear local initialized values manually; new early exits in this function need careful GMP cleanup.
- The implied-DO trip-count calculation divides by `step` after checking for zero but does not visibly special-case negative or already-exhausted ranges beyond `while (trip > 0)`. This likely matches existing frontend semantics, but changes here risk off-by-one DATA expansion.
- EQUIVALENCE substring conversion mutates refs from `REF_ARRAY` to `REF_SUBSTRING`, can remove a full `(:)` ref, and steals/copies character length expressions. Memory ownership and `e->ts.u.cl` mutation are delicate.
- EQUIVALENCE PROTECTED consistency uses a running count against object index, so it emits after the first mismatch and breaks out of the equivalence group. Diagnostics may depend on object order.
- `resolve_types` sets `ns->types_resolved = 1` only at the end. Any recursive `resolve_types` call before that point can revisit partially resolved namespace state unless guarded elsewhere.
- `resolve_codes` releases and restores `labels_obstack` around `gfc_resolve_code`. New code paths between initialization and release must not return early without restoring the obstack.
- `gfc_resolve` sets `ns->resolved = -1` during resolution, but its initial guard treats any nonzero value as already resolved. Recursive calls while this sentinel is set will return without doing work.

## Unresolved Cross-Chunk References

- The beginning of `resolve_fl_namelist` is outside this chunk, so earlier namelist member checks, local variables such as `nl` and `nlsym`, and preconditions for the tail checks are not visible here.
- Definitions and detailed behavior of flavor-specific resolution helpers (`resolve_fl_variable`, `resolve_fl_procedure`, `resolve_fl_namelist`, `resolve_fl_derived`, `resolve_fl_struct`) are outside this range.
- The parser and symbol-table code that initially sets `symbol_attribute` bits, `gfc_typespec` fields, array specs, formal argument lists, DATA lists, EQUIVALENCE chains, OpenMP/OpenACC metadata, and namespace links is not visible in this chunk.
- `symbol.cc(check_conflict)` is explicitly referenced as handling simple EQUIVALENCE constraints before this resolver's remaining checks.
- The implementation of executable statement resolution in `gfc_resolve_code` is outside this chunk; this range only prepares global state and calls it.
- Later pass behavior behind `gfc_run_passes` is not visible, so this report cannot determine how every mutation made during resolution is consumed by lowering or diagnostics.
- OpenMP/OpenACC helper implementations and the exact saved state layout in `struct gfc_omp_saved_state` are outside the chunk.
- Generated or externally declared constants/macros such as `CLASS_DATA`, `BT_*`, `FL_*`, `AS_*`, `INTMOD_ISO_FORTRAN_ENV`, `ISOFORTRAN_LOCK_TYPE`, `ISOFORTRAN_EVENT_TYPE`, `GFC_STD_*`, and `OPT_Wunused_label` are referenced but defined elsewhere.
