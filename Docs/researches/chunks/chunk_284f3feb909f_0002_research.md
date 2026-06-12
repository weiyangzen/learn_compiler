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
