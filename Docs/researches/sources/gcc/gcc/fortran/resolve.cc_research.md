# Research: sources/gcc/gcc/fortran/resolve.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_74f21e34dbca_0001: lines 1-9470
- chunk_284f3feb909f_0002: lines 9471-18207
- chunk_7d91ce3f60c5_0003: lines 18208-20697

## Synthesized Findings

### chunk_74f21e34dbca_0001 lines 1-9470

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


### chunk_284f3feb909f_0002 lines 9471-18207

# Chunk Research: chunk_284f3feb909f_0002

Source: `sources/gcc/gcc/fortran/resolve.cc`
Line range: 9471-18207

## Scope

This chunk starts in the closing part of `resolve_allocate_expr` and then covers a large middle section of the GNU Fortran resolver. The visible code resolves executable statements, rewrites some high-level Fortran constructs into lower-level internal `gfc_code` forms, validates data transfer and coarray synchronization statements, expands derived-type assignment/finalization support code, resolves top-level code chains, and then moves into symbol resolution for variables, procedures, finalizers, type-bound procedures, components, derived types, structures, and the beginning of namelist checks.

Because the range starts at line 9471, the setup and first half of `resolve_allocate_expr` are outside this chunk. Several helpers used heavily here are also defined earlier or later in `resolve.cc` or in other Fortran frontend files.

## APIs And Entry Points

Externally visible or non-static functions defined in this chunk:

- `gfc_type_is_extensible(gfc_symbol *)`: returns whether a derived/class type can be extended, rejecting `BIND(C)`, `SEQUENCE`, and unlimited polymorphic class data.
- `gfc_resolve_sync_stat(sync_stat *)`: resolves `STAT=` and `ERRMSG=` arguments shared by coarray synchronization constructs.
- `gfc_resolve_blocks(gfc_code *, gfc_namespace *)`: resolves the arm lists of block-like constructs and dispatches nested executable code.
- `caf_possible_reallocate(gfc_expr *)`: detects allocatable coarray array expressions whose full-array reference may need reallocation.
- `gfc_resolve_code(gfc_code *, gfc_namespace *)`: main executable-statement resolver for a code chain.

Major static helpers defined in this chunk:

- Allocation and selection: `resolve_allocate_deallocate`, `compare_cases`, `check_case_overlap`, `validate_case_label_expr`, `resolve_select`.
- Associate and polymorphic selection: `resolve_assoc_var`, `fixup_array_ref`, `build_loc_call`, `resolve_select_type`, `resolve_select_rank`.
- I/O and synchronization: `resolve_transfer`, `find_reachable_labels`, `resolve_lock_unlock_event`, `resolve_team_argument`, `resolve_scalar_variable_as_arg`, `resolve_scalar_argument`, `resolve_form_team`, `resolve_change_team`, `resolve_sync_team`, `resolve_end_team`, `resolve_critical`, `resolve_sync`, `resolve_branch`.
- WHERE/FORALL/DO CONCURRENT: `resolve_where_shape`, `resolve_where`, `gfc_resolve_assign_in_forall`, `gfc_resolve_where_code_in_forall`, `gfc_resolve_forall_body`, `gfc_max_forall_iterators_in_chain`, `gfc_count_forall_iterators`, `replace_in_expr_recursive`, `replace_in_code_recursive`, `gfc_replace_forall_variable`, `gfc_resolve_forall`, `resolve_block_construct`.
- Assignment expansion: `resolve_ordinary_assign`, `add_comp_ref`, `build_assignment`, `get_temp_from_expr`, `add_temp_assign_before_call`, `add_code_to_chain`, `generate_final_call`, `nonscalar_typebound_assign`, `is_finalizable_type`, `generate_component_assignments`, `resolve_ptr_fcn_assign`, `deferred_op_assign`.
- Symbol/procedure/type resolution: `resolve_values`, `resolve_bind_c_derived_types`, `gfc_verify_DTIO_procedures`, `decays_to_pointer`, `c_types_conform`, `compare_c_binding_arglists`, `gfc_verify_binding_labels`, `resolve_index_expr`, `resolve_charlen`, `is_non_constant_shape_array`, `build_init_assign`, `can_generate_init`, `apply_default_init`, `build_default_init_expr`, `apply_default_init_local`, `resolve_fl_var_and_proc`, `resolve_fl_variable_derived`, `deferred_requirements`, `resolve_fl_variable`, `compare_fsyms`, `resolve_fl_procedure`.
- Finalizer and type-bound procedure resolution: `gfc_resolve_finalizers`, `check_pdt_args`, `check_generic_tbp_ambiguity`, `resolve_tb_generic_targets`, `resolve_typebound_generic`, `get_checked_tb_operator_target`, `resolve_typebound_intrinsic_op`, `resolve_typebound_user_op`, `resolve_typebound_procedure`, `resolve_typebound_procedures`.
- Derived/component resolution: `add_dt_to_dt_list`, `ensure_not_abstract_walker`, `ensure_not_abstract`, `check_defined_assignments`, `resolve_component`, `cons_where`, `resolve_fl_struct`, `resolve_cyclic_derived_type`, `resolve_fl_derived0`, `resolve_fl_derived`, and the start of `resolve_fl_namelist`.

## Executable Statement Resolution

The opening lines finish `resolve_allocate_expr`. They enforce character length compatibility for typed allocation, temporarily remove the last array reference when checking variable-definition context, synthesize default initialization or event-type zero initialization in selected cases, force vtab publication for polymorphic allocations, require array/coarray allocate specs, reject illegal array section forms, and detect use of an allocate object in its own bounds.

`resolve_allocate_deallocate` validates `STAT` and `ERRMSG`, including scalar type requirements and same-statement allocation/deallocation conflicts. It checks duplicate allocate/deallocate objects by comparing base symbols and reference chains, handles subobject collisions, and then dispatches each allocation to `resolve_allocate_expr` or deallocation to `resolve_deallocate_expr`. For `ALLOCATE`, it also resolves a `MOLD` default initializer once, not once per object, and marks allocations that must derive array specs from `SOURCE` or `MOLD`.

`resolve_select` handles ordinary `SELECT CASE` and compiler-created computed `GOTO` selects. It validates the selection expression type and rank, warns for integer case labels outside the selection kind range, promotes integer/logical case expression kinds to cover case values, validates case label scalar/type/kind constraints, rejects logical ranges and repeated logical constants, removes unreachable ranges such as `CASE (5:3)`, sorts reachable case labels with a merge sort to detect overlaps, and removes dead blocks whose entire case list became unreachable.

`resolve_select_type` is a substantial transformer. It first resolves the SELECT TYPE block namespace, checks polymorphic selector requirements and coindexed-selector restrictions, validates repeated and incompatible `TYPE IS`/`CLASS IS`/default cases, and then changes the outer statement into an `EXEC_BLOCK`. It builds an internal `EXEC_SELECT_TYPE` that switches on the selector vptr address using an artificial `_loc` intrinsic call. For each case it creates or fills an associate-name binding for the active type, adds `_data` components for non-class cases, fixes rank/corank array refs, and wraps the case body in a new `EXEC_BLOCK`. `CLASS IS` cases are pulled out of the select list, sorted by extension depth, and lowered to an IF chain calling the runtime `is_extension_of` helper. The transformed nested blocks are resolved only after selector associations are installed.

`resolve_select_rank` performs a similar lowering for `SELECT RANK`: it resolves the block namespace, builds optional selector association, checks duplicate `RANK`, repeated `RANK DEFAULT`, repeated `RANK (*)`, and the `RANK (*)` restriction on pointer/allocatable selectors, then rewrites the construct into `EXEC_BLOCK` plus an internal `EXEC_SELECT_RANK`. For each non-default rank case it locates the generated temporary by a name encoding type and rank, attaches the selector association, wraps the case body in a block namespace, and resolves the resulting blocks.

`resolve_transfer` validates I/O data transfer elements. It strips parentheses, rejects `NULL()` in data transfer context, checks READ variable definition context, follows component references to the actual transferred type, discovers defined I/O procedures, records `dt->udtio`, enforces recursive DTIO for nested self-use, rejects polymorphic data transfer without DTIO, rejects derived types with pointer, allocatable, procedure-pointer, or private components unless permitted by DTIO, and rejects full references to assumed-size arrays.

`gfc_resolve_code` is the main dispatcher. It installs a `code_stack` frame, computes reachable labels, handles FORALL/DO CONCURRENT state, recurses into OpenACC/OpenMP and ordinary block arms with the proper workshare and concurrent flags, resolves expressions, and then validates or rewrites each `EXEC_*` node. Important cases include coarray assignment lowering to `caf_send`, pointer-function assignment rewriting, ordinary assignment and component-assignment expansion, pointer assignment validation, branch validation, I/O spec resolution with branch-target checks, transfer resolution, OpenACC/OpenMP directive resolution, and locality resolution for `DO CONCURRENT`.

## WHERE, FORALL, Branching, And Coarray Constructs

`find_reachable_labels` builds a bitmap of labels visible from the current block and merges parent labels. `resolve_branch` then uses that state to reject undefined or invalid branch targets, warn about self-branches, reject branches leaving `CRITICAL`, `DO CONCURRENT`, or `CHANGE TEAM`, allow branches to enclosing END labels, and issue a legacy-standard notification for branches outside the same block.

`resolve_where_shape` compares ranks and compile-time dimension sizes when available. `resolve_where` validates WHERE and ELSEWHERE masks as logical arrays, checks mask and assignment-target shape consistency against the outermost mask, marks finalizable assignment targets, resolves user-defined assignments in WHERE, and rejects unsupported statements inside WHERE bodies.

The FORALL/DO CONCURRENT logic tracks active index variables in static `var_expr`, `nvar`, and `total_var` state. `gfc_resolve_forall` warns about obsolescent FORALL, counts nested iterators, records indices, rejects array-valued index variables and duplicate outer indices, rewrites references to shadow variables for DO CONCURRENT type-spec locality, resolves assignments inside the body for many-to-one diagnostics, resolves nested blocks, and frees only the frame's recorded index expressions. The custom replacement walkers visit expression references, array subscripts, substring bounds, function actuals, constructors, select-case labels, and selected code-node fields.

Coarray and team helpers validate `LOCK`, `UNLOCK`, `EVENT POST`, `EVENT WAIT`, `FORM TEAM`, `CHANGE TEAM`, `SYNC TEAM`, `END TEAM`, `SYNC ALL`, `SYNC IMAGES`, and `SYNC MEMORY` argument types. `resolve_critical` creates an artificial coarray lock variable when library coarray support is enabled. `resolve_change_team` resolves the block and then moves deferred coarray bound expressions from association records into the associate-name array spec.

## Assignment Expansion And Finalization

`resolve_ordinary_assign` first lets overloaded or type-bound assignment convert the node to a call. Otherwise it validates procedure-pointer component LHS cases, DEC character conversions, unsigned operations, BOZ literal conversions, character truncation warnings, vector-subscript temporaries, pure and implicit-pure restrictions, polymorphic assignment restrictions, coindexed allocatable ultimate component restrictions, derived/class data component insertion, vtab publication, and final `gfc_check_assign`.

`resolve_ptr_fcn_assign` lowers `ptr_fcn(args) = expr` into a pointer assignment to an artificial temporary followed by ordinary assignment to that temporary. It requires the function result to have `POINTER`, fixes temporary attributes, and creates a fresh charlen for deferred character pointer results.

`deferred_op_assign` handles deferred-length character array assignments from operator expressions with LHS/RHS dependencies. It creates a temporary with a distinct charlen, rewrites the original assignment to assign to the temporary first, and appends a second assignment from the temporary back to the original LHS.

`generate_component_assignments` expands derived-type intrinsic assignment when components require type-bound defined assignment or finalization. It may wrap the original assignment in a block namespace, create temporaries so function RHS expressions are evaluated once, emit a leading intrinsic assignment and per-component assignments, call back into `gfc_resolve_code` to detect whether a component assignment resolves to a defined assignment, handle INOUT or finalizable INTENT(OUT) first arguments through temporaries, preserve allocatable LHS state with generated `ALLOCATED`, pointer assignment, `ASSOCIATED`, and `NULL()` code, prepend temporary assignments, and emit explicit final calls for temporary function results.

`generate_final_call` constructs a call to the selected finalizer with the object, a `STORAGE_SIZE / NUMERIC_STORAGE_SIZE` size argument, and a logical flag indicating coarray finalization. It depends on `gfc_is_finalizable` and finalizer lookup outside this chunk.

## Symbol, Procedure, And Binding Resolution

`resolve_values` resolves and checks initialization expressions, including structure constructors and deprecated parameter warnings.

The BIND(C) logic includes `resolve_bind_c_derived_types`, `gfc_verify_DTIO_procedures`, `compare_c_binding_arglists`, and `gfc_verify_binding_labels`. It verifies derived-type C interoperability, DTIO interfaces, procedure binding-label collisions with global symbols, return type compatibility, argument type/rank/VALUE/array-spec compatibility, and variable/procedure binding label conflicts. Pedantic mode changes case sensitivity and rank strictness.

`resolve_charlen`, `resolve_index_expr`, and `is_non_constant_shape_array` resolve specification expressions, simplify them, enforce integer scalar character lengths, clamp negative character lengths to zero, reject overly large string lengths, and identify automatic or otherwise nonconstant-shape arrays.

Default initialization is split between static and executable initialization. `build_init_assign` prepends an `EXEC_INIT_ASSIGN` to a namespace's code, including special handling for contained functions and explicit results. `apply_default_init_local` prefers static initializers for saved or implicitly saved locals when legal, otherwise injects entry assignments. `apply_default_init` and `resolve_fl_variable_derived` generate initializers for derived/class objects subject to pointer, allocatable, intent, module, and default-initializer constraints.

`resolve_fl_var_and_proc`, `resolve_fl_variable`, and `resolve_fl_procedure` enforce shared variable/procedure constraints. They validate deferred-shape arrays, pointer/allocatable array shape rules, CLASS extensibility and dummy/allocatable/pointer requirements, deferred type parameters, character length rules, automatic SAVE conflicts, illegal initializers, private-type exposure through public procedures and interfaces, statement-function restrictions, elemental result restrictions, pure-function polymorphic allocatable result restrictions, BIND(C) procedure interoperability, conflicts between PROCEDURE and SAVE/INTENT/RESULT/EXTERNAL attributes, module procedure versus interface characteristic matches, and mandatory explicit interfaces for BIND(C).

## Finalizers And Type-Bound Procedures

`gfc_resolve_finalizers` recursively resolves parent and component finalizers, handles PDT finalizer list copying from templates to instances, validates each final procedure as a subroutine with exactly one non-pointer, non-allocatable, non-optional, non-INTENT(OUT) dummy of the derived type, enforces assumed-rank uniqueness, detects duplicate rank/kind finalizers, removes invalid finalizer nodes from the list, warns if only array finalizers exist, and marks the vtab finalizer component referenced.

Type-bound generic resolution is centered on `resolve_tb_generic_targets`. It resolves each generic target to a direct or inherited specific binding, rejects generics targeting generics, checks ambiguity against sibling and inherited targets, rejects a generic overwriting an inherited specific binding, and records function/subroutine attributes from the first target.

`resolve_typebound_intrinsic_op` and `resolve_typebound_user_op` resolve operator bindings as generics, locate overridden parent bindings, require a passed-object dummy for operators, verify intrinsic or user-defined operator interfaces, and for public non-deferred intrinsic operator bindings add the target to the ordinary namespace operator interface list while avoiding duplicate submodule/PDT additions.

`resolve_typebound_procedure` resolves specific bindings. It accepts deferred bindings only with a valid interface, otherwise requires a module procedure or external procedure with explicit interface. It resolves or repairs use-associated procedure attributes, sets binding function/subroutine flags, finds and validates the PASS argument, enforces CLASS scalar non-pointer non-allocatable passed-object dummy rules, handles PDT template/type parameter restrictions, checks override legality against parent bindings, and rejects name collisions with direct or inherited components.

`resolve_typebound_procedures` drives all of the above for a derived type, resolving the parent first, installing global state (`resolve_bindings_derived`, `resolve_bindings_result`, `containing_dt`), traversing specific/generic/user-op binding trees, resolving intrinsic operator bindings, and returning the aggregate result.

## Component And Derived-Type Resolution

`resolve_component` validates individual derived-type or structure components. It skips artificial components, rejects illegal coarray components, propagates `CONTIGUOUS` to CLASS data, enforces `CONTIGUOUS` only on array pointers, checks BIND(C) character component length one, instantiates PDT components where needed, resolves procedure pointer component interfaces and copies interface result attributes, validates PPC PASS arguments, resolves component type specs, sets parent-component accessibility, rejects component names colliding with inherited type-bound procedures, resolves character lengths, adds hidden deferred-length fields, rejects private component types in public types, rejects polymorphic components in SEQUENCE/BIND(C), checks SEQUENCE component types, normalizes generic derived-type references, creates vtabs for self-allocatable components, adds pointer component derived types to the global derived-type list, resolves array specs, and validates component initializers.

`resolve_fl_struct` resolves DEC structure/union components and rejects multiple union initializers. `resolve_cyclic_derived_type` performs a graph search through derived and CLASS components to mark recursive derived types, which later affects deallocation/finalization support. `resolve_fl_derived0` handles the component-level phase for derived types: parent coarray-component checks, parent-first resolution, abstract extensibility checks, cyclic marking, component resolution, coarray token component injection for library coarrays, defined-assignment component discovery, inherited defined-assignment flags, abstract deferred-binding enforcement, PDT parameter component checks, and insertion into the global derived-type list.

`resolve_fl_derived` is the full derived-type resolver after the enclosing module has been parsed. It checks generic function/type name conflicts, rejects undeclared derived types, resolves finalizers, fixes incomplete CLASS symbols and PDT class components, resolves the component-level phase, resolves type-bound procedures, and forces accessible module vtabs to be referenced so SELECT TYPE compares shared vptr addresses across external procedures.

The chunk ends inside `resolve_fl_namelist`. The visible part rejects assumed-size arrays, assumed-shape arrays under older standards, nonconstant shape, nonconstant character length, PRIVATE objects in PUBLIC namelists, and derived namelist objects with allocatable or pointer components subject to standard gating.

## State And Mutations

Important mutable global or file-scope state used in this chunk:

- `cs_base` and `labels_obstack`: active code-stack frame and reachable-label bitmaps for branch validation.
- `forall_flag` and `gfc_do_concurrent_flag`: track resolution context for FORALL and DO CONCURRENT and alter diagnostics such as many-to-one assignment warnings.
- `omp_workshare_flag`: controls assignment restrictions while resolving OpenMP WORKSHARE regions.
- `current_entry_id`: updated on `EXEC_ENTRY`.
- `specification_expr` and `specification_expr_symbol`: temporarily set while resolving variable array bounds and character lengths.
- `component_assignment_level`, `tmp_head`, `tmp_tail`, and `finalizable_comp`: shared state for recursive generated component-assignment expansion.
- `resolve_bindings_derived`, `resolve_bindings_result`, and `containing_dt`: shared state used by type-bound procedure tree-walker callbacks.
- `gfc_current_ns`: temporarily changed while resolving transformed SELECT TYPE/RANK blocks.
- `gfc_derived_types`: updated through `add_dt_to_dt_list` for backend derived-type identity.

The code mutates many AST and symbol fields in place: `gfc_code::op`, `expr1` through `expr4`, `block`, `next`, `ext.actual`, `ext.block.ns`, `ext.block.assoc`, `resolved_sym`, and `resolved_isym`; `gfc_case::low`, `high`, `left`, `right`, and `unreachable`; symbol attributes such as `class_ok`, `dimension`, `codimension`, `allocatable`, `pointer`, `referenced`, `recursive`, `defined_assign_comp`, `error`, and `binding_label`; component attributes and type specs; charlen linked lists; and derived-type finalizer/type-bound binding lists.

## Dependencies

This chunk depends on earlier `resolve.cc` helpers for expression and call resolution, including `resolve_symbol`, `gfc_resolve_expr`, `resolve_call`, `resolve_typebound_subroutine`, `resolve_ppc_call`, `resolve_forall_iterators`, `resolve_locality_spec`, `find_forall_index`, `gfc_check_vardef_context`, `gfc_check_pointer_assign`, `gfc_extend_assign`, `gfc_check_assign`, `gfc_check_assign_symbol`, `gfc_resolve_iterator`, `gfc_resolve_do_iterator`, `resolve_deallocate_expr`, and the first half of `resolve_allocate_expr`.

It also relies on parser and module invariants from the wider Fortran frontend: `gfc_code`, `gfc_expr`, `gfc_symbol`, `gfc_component`, `gfc_namespace`, `gfc_case`, `gfc_array_spec`, `gfc_ref`, `gfc_typebound_proc`, `gfc_tbp_generic`, `gfc_finalizer`, and OpenACC/OpenMP resolution entry points. Runtime lowering and intrinsic dependencies include CAF intrinsics (`caf_send`), vtab lookup/creation (`gfc_find_vtab`, `gfc_find_derived_vtab`), finalization helpers, `LOC`, `STORAGE_SIZE`, `ALLOCATED`, `ASSOCIATED`, `NULL`, and `is_extension_of`.

Standard-gating and diagnostic behavior depends on global flags and options such as `flag_coarray`, `flag_unsigned`, `flag_realloc_lhs`, `flag_dec_char_conversions`, `warn_surprising`, `warn_character_truncation`, `pedantic`, `gfc_option.allow_std`, and `flag_max_stack_var_size`.

## Risks And Edge Cases

- The chunk begins mid-`resolve_allocate_expr`; any audit of allocation semantics must include the preceding local setup for `dimension`, `codimension`, `pointer`, `unlimited`, `ref2`, and source/mold/type-spec checks.
- Many transformations overwrite existing `gfc_code` nodes in place. Misordered resolution can leave nested blocks resolved before associations or temporary symbols are installed; `SELECT TYPE` and `SELECT RANK` explicitly delay inner block resolution to avoid that.
- Several routines depend on parser invariants and use assertions or direct dereferences, for example non-null allocate objects, lock/event expressions, CLASS data components, finalizer dummy lists, and type-bound binding targets.
- The custom DO CONCURRENT shadow replacement walker is broad but not a general-purpose AST walker. It handles many expression and block forms visible here, but future executable fields or block namespace storage could be missed unless updated.
- `generate_component_assignments` is recursive and uses file-scope temporary-chain state. It has an explicit TODO for multiple part-array references and emits a warning instead of expanding in that case.
- Type-bound procedure resolution uses file-scope callback state while traversing symtrees. It assumes traversal is not reentered for a different containing derived type without restoring that state.
- Some name generation uses fixed-size buffers and conventional GCC symbol prefixing. The code relies on `GFC_MAX_SYMBOL_LEN` and generated-name schemes for SELECT TYPE/RANK temporaries, critical locks, and assignment temporaries.
- Binding-label verification clears `sym->binding_label` or sets `sym->error` to suppress repeated diagnostics, which affects later passes that might otherwise expect the original binding label.
- Finalizer resolution removes invalid nodes from finalizer lists while iterating. Later code should not retain external pointers to removed finalizer nodes.
- Coarray support diverges depending on `flag_coarray == GFC_FCOARRAY_LIB`; critical sections, assignment lowering, event initialization, and caf-token component injection have library-specific behavior.

## Unresolved Cross-Chunk References

- The full behavior of `resolve_allocate_expr` is split: this chunk only contains its tail from line 9471 onward.
- The main symbol-resolution dispatcher `resolve_symbol`, `resolve_types`, and later completion of `resolve_fl_namelist` are outside this range.
- Procedure, expression, and type-bound call resolution helpers are defined earlier in `resolve.cc`, including generic/specific call resolution, actual argument checks, procedure interface checks, intrinsic resolution, and expression rank/type resolution.
- OpenACC/OpenMP block and directive resolvers are external to this chunk.
- Vtab, class, PDT, DTIO, finalization, CAF, array-spec, and C-interoperability helpers are implemented elsewhere in the Fortran frontend and are required to understand backend artifacts produced by this resolver.


### chunk_7d91ce3f60c5_0003 lines 18208-20697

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

