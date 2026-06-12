# Chunk Research: chunk_74f21e34dbca_0001

Source path: `sources/gcc/gcc/fortran/resolve.cc`  
Line range: 1-9470

## Scope

This chunk is the opening and central expression/procedure-resolution portion of GCC Fortran's `resolve.cc`. It establishes resolver-wide state, resolves procedure interfaces and formal argument lists, rewrites alternate entries, validates COMMON blocks, resolves structure constructors, resolves function/subroutine calls, resolves operators, variables, references, type-bound calls, iterators, DO CONCURRENT locality specs, FORALL iterators, DEALLOCATE objects, symbol-in-expression queries, allocation initialization helpers, and the beginning of ALLOCATE-object validation.

The chunk ends inside `resolve_allocate_expr`, before that function's full implementation and before the later statement-level resolver machinery.

## APIs and Entry Points

- `gfc_resolve_formal_arglist(proc)` resolves dummy arguments early, sets default types/flavors, resolves dummy array specs under `specification_expr`, enforces PURE/ELEMENTAL/statement-function dummy constraints, and marks procedures as requiring explicit interfaces when needed.
- `gfc_resolve_intrinsic(sym, loc)` resolves an already-known intrinsic into function/subroutine attributes, intrinsic formal arguments, purity/elementality, and current-standard availability.
- `gfc_explicit_interface_required(sym, errmsg, err_len)` reports whether an external procedure needs an explicit interface due to dummy/result characteristics, elemental non-intrinsic status, or `BIND(C)`.
- `gfc_lookup_function_fuzzy(fn, symroot)` collects known procedure candidates from a symbol tree and returns a closest-name suggestion for untyped functions.
- `gfc_pure_function(e, name)` and `gfc_implicit_pure_function(e)` classify resolved function expressions and procedure pointer components for PURE/FORALL/DO CONCURRENT checks.
- `gfc_resolve_index_1`, `gfc_resolve_index`, and `gfc_resolve_dim_arg` validate and convert array indices and intrinsic `DIM` arguments.
- `gfc_resolve_substring(ref, equal_length)` validates substring bounds and can request removal of identity substrings.
- `gfc_resolve_substring_charlen(e)` synthesizes character length expressions for substring references.
- `gfc_resolve_ref(expr)` resolves array/component/substring/inquiry reference chains, enforces part-reference constraints, rewrites PDT and LEN inquiry scalar cases, and may delete equal-length substring refs.
- `gfc_expression_rank(e)` and `gfc_op_rank_conformable(op1, op2)` compute rank/corank/shape and operator conformability.
- `gfc_fixup_inferred_type_refs(e)` repairs references for associate names whose type was inferred before the selector was fully resolved.
- `gfc_resolve_character_operator(e)` and `fixup_charlen(e)` ensure character expressions have usable `gfc_charlen` data.
- `gfc_is_expandable_expr(e)` identifies array constructors containing parameter/variable expressions that should be expanded.
- `gfc_resolve_expr(e)` is the main public expression-resolution dispatcher for operators, conditionals, variables, functions, component calls, procedure pointer components, array constructors, structure constructors, constants, nulls, and substrings.
- `gfc_resolve_iterator(iter, real_ok, own_scope)` resolves DO-loop iterator variables and bounds, converts bound kinds/types to the loop variable, and emits zero-trip/overflow warnings.
- `find_forall_index(expr, sym, f)` finds use of a FORALL index variable in expressions.
- `gfc_find_sym_in_expr(sym, e)`, `gfc_expr_to_initialize(e)`, and helper routines near the allocation section provide reusable expression traversal/copying services for later resolver and trans phases.

Many additional static helpers form local APIs: procedure interface resolution, COMMON block resolution, generic/specific/unknown function and subroutine resolution, import-status checks, elemental dependency insertion, operator resolution, array-reference normalization, type-bound and PPC call lowering, locality-spec validation, FORALL iterator validation, DEALLOCATE validation, and ALLOCATE conformance checking.

## Control Flow

Early namespace/procedure resolution starts with `resolve_formal_arglists`, `resolve_contained_functions`, and `resolve_entries`. Formal argument resolution walks procedure formals, recurses into procedure dummy interfaces, sets default types, resolves bounds/character lengths as specification expressions, converts ambiguous deferred-shape dummies to assumed-shape when appropriate, and enforces dummy constraints. Alternate entry resolution creates an artificial `master.N.name` procedure, inserts an `EXEC_ENTRY`, merges all entry formals, flags not-always-present dummies, and reconciles result characteristics.

COMMON block resolution is recursive over the common symtree. `resolve_common_blocks` calls `resolve_common_vars`, updates/checks global symbols, validates binding labels, rejects conflicts with modules/programs/parameters/intrinsics, and enforces restrictions on initialized COMMON variables, automatic arrays, unlimited polymorphism, and derived-type components.

Expression resolution funnels through `gfc_resolve_expr`. It saves and restores contextual booleans (`inquiry_argument`, `actual_arg`, `first_actual_arg`), optionally fixes submodule dummy references, then dispatches by expression kind. `EXPR_FUNCTION` and `EXPR_VARIABLE` first pass through `check_host_association`, which may rewrite a host-associated function/variable reference into the correct contained or external procedure form. Functions go through `resolve_function`; variables go through `resolve_variable`.

Function and subroutine calls share the same broad algorithm. Actual argument lists are resolved first with `resolve_actual_arglist`, including procedure-actual disambiguation, `%VAL/%LOC/%REF` checks, assumed-size reference handling, generic-as-actual checks, elemental-procedure restrictions, coindexed ultimate-pointer checks, and implicit-none-external diagnostics. The callee is then classified by `procedure_kind` as generic, specific, or unknown, and resolved through the matching `resolve_*_f` or `resolve_*_s` path. Intrinsics use `gfc_intrinsic_*_interface`; generics search interface lists and parent scopes; specifics attach explicit symbols; unknowns become dummy/external or intrinsic calls. Calls also update global-procedure records, purity state, recursion diagnostics, elemental actual conformance, and outer-array dependency flags.

Operator resolution recursively resolves operands, then typechecks intrinsic operators or defers to overload lookup through `gfc_extend_expr`. It handles numeric, character concatenation, logical, relational, user-defined operators, BOZ operands, DEC Hollerith/logical-integer extensions, unsigned restrictions, array-rank conformability, character-length propagation, and simplification. Under `-fdec`, logical integer operations can be rewritten into intrinsic bitwise function calls by `logical_to_bitwise`.

Reference resolution first attaches missing array specs, then resolves array refs, substring refs, and component constraints. Array refs resolve bounds/strides/index ranks, canonicalize full-array refs into explicit ranges, infer element/section/full types, validate coarray team/stat image selectors, and compare references against specs. Component and part-reference checks enforce Fortran restrictions on multiple nonzero-rank part refs and pointer/allocatable components to the right of array part refs. PDT and inquiry references may force array refs to scalar element refs.

Type-bound and procedure-pointer-component calls are lowered to ordinary function/subroutine calls or dynamic vtable component calls. The code extracts/inserts passed-object arguments, resolves generic TBPs to specific bindings, checks abstract base objects and scalar passed objects, handles PASS/NOPASS positioning, rewrites CLASS dispatch through `_vptr` components for overridable bindings, and then reuses `resolve_call` or `gfc_resolve_expr`.

Iterator/locality control flow validates loop and FORALL triplets, converts bound kinds, diagnoses zero strides and suspicious constant loops, checks FORALL index usage in triplet specs, and enforces Fortran 2023 DO CONCURRENT locality rules. `resolve_locality_spec` uses a hash set and symbol `mark` fields to detect duplicate locality entries, invalid iterator/local variables, DEFAULT(NONE) omissions, REDUCE operator/type compatibility, and unused locality-spec variables.

The allocation section starts with DEALLOCATE checks and then enters `resolve_allocate_expr`. In this chunk it resolves the allocate object, determines whether the ultimate object/component is allocatable or pointer, tracks coindexed references, validates `SOURCE=` type/rank/kind/character-length compatibility, rejects `NULL()` as `SOURCE=`, and rejects LOCK_TYPE/EVENT_TYPE source expressions for coarray allocate objects. The function continues beyond this chunk.

## State and Mutations

- File-global resolver context includes `cs_base`, `forall_flag`, `gfc_do_concurrent_flag`, `actual_arg`, `first_actual_arg`, `omp_workshare_flag`, `specification_expr`, `specification_expr_symbol`, `current_entry_id`, `labels_obstack`, `inquiry_argument`, `need_full_assumed_size`, and PDT constructor temporaries `param_list`, `param_tail`, `param`.
- The resolver mutates `gfc_symbol` attributes heavily: procedure kind, flavor, function/subroutine flags, dummy/entry state, `always_explicit`, purity, elementality, result type/specs, `host_assoc`, `array_outer_dependency`, `entry_id`, `resolve_symbol_called`, global usage, and deprecated/reference bits.
- Expressions are not just checked; they are rewritten. Examples include converting procedure-looking actuals to variables, adding full-array refs to associate names, replacing inferred KIND inquiries with constants, deleting equal-length substring refs, converting structure-constructor character parameter refs into array constructors, converting component calls to `EXPR_FUNCTION`, rewriting logical integer operators to intrinsic calls, and attaching `_vptr`/procedure components for dynamic dispatch.
- Reference chains are normalized in place: array refs gain specs and inferred dimension types, full refs become explicit range refs, substring refs can be removed, PDT component pointers can be swapped from template to instance components, and scalar PDT/inquiry references can rewrite array refs to scalar element refs with bounds checks suppressed.
- Procedure actual lists are mutated by PASS insertion and by generic resolution probes. Type-bound generic matching uses copied actual lists for candidate checks, while successful static resolution moves actual lists from component-call nodes into ordinary call/function nodes.
- The code uses symbol `mark` fields temporarily for DO CONCURRENT locality usage tracking and clears/removes unused locality list entries.

## Dependencies

This chunk depends on GCC/gfortran front-end data structures and helpers from `gfortran.h`, `arith.h`, `dependency.h`, `data.h`, `target-memory.h`, and `constructor.h`. Important external services include:

- Symbol/namespace APIs: `gfc_find_symbol`, `gfc_find_sym_tree`, `gfc_get_ha_symbol`, `gfc_get_ha_sym_tree`, `gfc_traverse_ns`, `gfc_commit_symbols`, `gfc_current_ns`, `gfc_global_ns_list`, `gfc_gsym_root`.
- Type and interface APIs: `gfc_compare_types`, `gfc_compare_interfaces`, `gfc_compare_array_spec`, `gfc_type_compatible`, `gfc_convert_type`, `gfc_convert_type_warn`, `gfc_type_convert_binary`, `gfc_set_default_type`, `gfc_get_default_type`.
- Intrinsic APIs: `gfc_is_intrinsic`, `gfc_find_function`, `gfc_find_subroutine`, `gfc_intrinsic_func_interface`, `gfc_intrinsic_sub_interface`, `gfc_copy_formal_args_intr`, `gfc_check_intrinsic_standard`, `gfc_intrinsic_function_by_id`.
- Expression/ref APIs: `gfc_resolve_array_spec`, `gfc_resolve_array_constructor`, `gfc_resolve_character_array_constructor`, `gfc_simplify_expr`, `gfc_expand_constructor`, `gfc_expr_attr`, `gfc_variable_attr`, `gfc_check_vardef_context`, `gfc_traverse_expr`, `gfc_expr_walker`, `gfc_code_walker`.
- Array/dependency APIs: `gfc_ref_dimen_size`, `gfc_array_dimen_size`, `gfc_check_conformance`, `gfc_check_dependency`, `gfc_ref_needs_temporary_p`, `add_temp_assign_before_call` (declared here, implemented later).
- OOP/PDT APIs: `CLASS_DATA`, `gfc_find_component`, `gfc_get_pdt_instance`, `gfc_find_typebound_proc`, `gfc_get_derived_super_type`, `gfc_find_derived_vtab`, `gfc_add_vptr_component`, `gfc_add_component_ref`, `gfc_get_proc_ptr_comp`, `gfc_ppc_use`.
- Diagnostics and options: `gfc_error`, `gfc_error_now`, `gfc_warning`, `gfc_notify_std`, `gfc_errors_to_warnings`, `flag_recursive`, `flag_dec`, `flag_unsigned`, `flag_frontend_optimize`, `pedantic`, `warn_*`, and `gfc_option`.

## Risks and Edge Cases

- Context booleans such as `actual_arg`, `first_actual_arg`, `inquiry_argument`, `specification_expr`, and `need_full_assumed_size` are global-like state. Early returns must restore them correctly; this chunk uses cleanup labels or explicit save/restore in some places, but several paths are subtle.
- Many resolver paths mutate expression trees during validation. Re-resolving already-mutated expressions can produce incorrect types; `do_not_resolve_again` for unlimited-polymorphic select-rank temporaries is one explicit guard.
- `check_assumed_size_reference` contains a FIXME saying one `AR_FULL` comparison is wrong, indicating known uncertainty around assumed-size array diagnostics.
- Host association correction can convert an array reference into a function actual list and recursively call `gfc_resolve_expr`; this is powerful but sensitive to ambiguous parser state.
- Type-bound generic resolution resolves copied actual lists for matching. Candidate matching may still have side effects through expression resolution on copied expressions and depends on correct PASS/NOPASS handling.
- Several checks deliberately continue after emitting diagnostics to reduce cascades; callers must not assume all invalid trees are fully normalized.
- COMMON/global-procedure resolution may recursively resolve another namespace and temporarily swaps `gfc_derived_types`; incorrect restoration would contaminate backend declarations.
- Operator overload fallback is interleaved with intrinsic error paths. Changes to intrinsic typing, BOZ handling, DEC extensions, or unsigned restrictions can affect whether user-defined operators are considered.
- DO CONCURRENT locality validation uses `gfc_symbol::mark` as temporary state and removes unused locality entries. Any future concurrent traversal or nested use must preserve mark discipline.
- Allocation validation is only partially visible in this chunk. The full risk profile for ALLOCATE requires the next chunk, including type-spec, array-spec, STAT/ERRMSG, coarray, and finalization/default-initialization handling.

## Unresolved Cross-Chunk References

- `resolve_symbol`, `resolve_fl_derived0`, `resolve_fl_struct`, `resolve_fl_derived`, `is_non_constant_shape_array`, and `add_temp_assign_before_call` are declared or used here but implemented later or elsewhere.
- `resolve_allocate_expr` continues past line 9470, so ALLOCATE resolution is incomplete in this chunk.
- Later code likely calls the static helpers here from statement-level resolution (`gfc_resolve_code`, branch/label checks, allocate/deallocate statement orchestration, namespace resolution). Those callers are outside this chunk.
- `cs_base`, `labels_obstack`, `forall_flag`, `omp_workshare_flag`, `gfc_do_concurrent_flag`, and `current_entry_id` are set/managed by later statement-resolution code, while this chunk mostly consumes them.
- The actual implementation and call sites for `resolve_allocate_deallocate`, branch target validation, and final namespace resolution are outside this line range.
