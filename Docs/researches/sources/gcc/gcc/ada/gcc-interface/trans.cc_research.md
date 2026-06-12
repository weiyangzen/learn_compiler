# Research: sources/gcc/gcc/ada/gcc-interface/trans.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3e53d55bc4d6_0001: lines 1-7497
- chunk_056f5e02ddb3_0002: lines 7498-11602

## Synthesized Findings

### chunk_3e53d55bc4d6_0001 lines 1-7497

# Chunk Research: chunk_3e53d55bc4d6_0001

Source path: `sources/gcc/gcc/ada/gcc-interface/trans.cc`  
Line range: 1-7497

## Scope

This chunk is the opening and first major body of GNAT's Ada-to-GCC-tree translator.  It includes translator-wide state, the `gigi` backend entry point, helpers for lvalue and constant handling, attribute lowering, case and loop lowering, named return value optimization, subprogram body lowering, atomic/storage-model access classification, call lowering, handled statement and exception lowering, compilation-unit elaboration, raise-check lowering, namespace support, and the beginning of the central `gnat_to_gnu` dispatcher through the binary/logical operator case.  The file continues after this chunk in the middle of that operator case.

## Visible APIs and Entry Points

- `gigi(...)` is the externally visible backend entry point for this chunk.  It wires front-end table pointers, initializes line maps, built-in Ada/GCC types, runtime helper declarations, exception support, floating-point support, builtins, stack-check state, and then translates the root compilation unit.  It also validates unchecked conversions, compiles generated elaboration procedures, destroys GNAT translation state, and clears `Current_Error_Node`.
- `gnat_to_gnu(Node_Id)` is the main GNAT node dispatcher.  This chunk contains its prologue and cases from lexical/literal nodes through part of expression/operator translation.  It sets source locations, handles type-annotation-only shortcuts, temporarily enters the elaboration procedure for top-level statements, dispatches to helper translators, and applies atomic/storage-model loads in name/component cases.
- `Call_to_gnu(...)` lowers Ada function/procedure calls.  It handles direct calls, access-to-subprogram calls, frontend builtins (`BUILT_IN_EXPECT`, `BUILT_IN_LIKELY`, `BUILT_IN_UNLIKELY`), stubbed subprograms, by-reference and copy-in/copy-out parameters, variadic C convention parameters, return temporaries, return-slot optimization choices, atomic stores, storage model stores, and post-call copy-back.
- `Subprogram_Body_to_gnu(Node_Id)` lowers `N_Subprogram_Body` into a GCC `FUNCTION_DECL` body.  It manages existing specs, thunks, invisible-reference returns, copy-in/copy-out return labels/variables, local declaration processing, handled statement lowering, at-end finalizers, parameter annotation, named return value finalization, and final `rest_of_subprog_body_compilation`.
- `Compilation_Unit_to_gnu(Node_Id)` creates and records a synthetic elaboration procedure for a unit, processes specs/context items/aux declarations/unit body/inlined subprograms/post-unit actions, forces compile-time pragma expression annotation, and defers final compilation of the elaboration procedure to `gigi`.
- `Attribute_to_gnu(...)`, `Identifier_to_gnu(...)`, `Pragma_to_gnu(...)`, `Case_Statement_to_gnu(...)`, `Loop_Statement_to_gnu(...)`, `Handled_Sequence_Of_Statements_to_gnu(...)`, `Exception_Handler_to_gnu(...)`, `Raise_Error_to_gnu(...)`, and `Range_to_gnu(...)` are major helper translators called by `gnat_to_gnu`.
- Utility predicates and builders include `lvalue_required_p`, `lvalue_for_aggregate_p`, `constant_decl_with_initializer_p`, `fold_constant_decl_in_expr`, `Gigi_Types_Compatible`, `Full_View_Of_Private_Constant`, `build_raise_check`, `get_type_length`, `inside_loop_p`, `find_loop_for`, `find_loop`, `make_invariant`, `independent_iterations_p`, `build_return_expr`, `get_atomic_access`, `simple_atomic_access_required_p`, `storage_model_access_required_p`, `create_temporary`, `create_init_temporary`, `return_slot_opt_for_pure_call_p`, `build_noreturn_cond`, `lhs_or_actual_p`, `unchecked_conversion_nop`, `statement_node_p`, `get_or_create_namespace`, and `get_namespace`.

## Control Flow

The top-level flow starts in `gigi`.  It installs pointers to GNAT front-end tables, records file/line maps for debug locations, sets deterministic global naming, initializes GNAT-to-GCC mapping utilities, creates standard Ada type mappings, declares runtime helpers (`__gnat_malloc`, `__gnat_free`, `__gnat_realloc`, overflow helpers, exception hooks, raise helpers, last-chance handler fallback), initializes EH/FP/builtins, and then calls `Compilation_Unit_to_gnu`.  After the main unit is translated, `gigi` processes queued unchecked-conversion validations and queued elaboration procedures, compiling nonempty ones and marking empty ones with `Set_Has_No_Elaboration_Code`.

`Compilation_Unit_to_gnu` wraps unit elaboration in a synthetic `elabs` or `elabb` procedure pushed on `gnu_elab_proc_stack`.  It may first process a library spec for package/subprogram bodies, then handles type-annotation-only special cases, context pragmas/with/use clauses, auxiliary declarations, the unit itself, selected inlined subprogram bodies, post-unit pragmas/actions, limited-with finalization, and compile-time error/warning expressions.  It saves the constructed statement group as `DECL_SAVED_TREE` of the elab procedure and records an `elab_info` node for later compilation by `gigi`.

`gnat_to_gnu` is the central dispatcher.  It updates `Current_Error_Node` and `input_location`, returns empty/null trees when `type_annotate_only` requires skipping executable code, and enters the current elaboration procedure for top-level statements.  In the visible cases, it translates identifiers, literals, pragmas, type/object/renaming declarations, dereferences, indexed/sliced/selected components, attributes, references, aggregates, nulls, conversions, membership tests, divide, and the opening of most binary/logical operators.  The current chunk stops immediately after vector operands are converted to representative arrays in the binary/logical operator case; remaining operator lowering is in a later chunk.

`Identifier_to_gnu` chooses the entity and result type, accounting for full views of private constants, actual subtypes, packed array implementation types, dereferences of extended access types, constants with address clauses, constants with initializers, by-reference declarations, component-pointer parameters, constant renamings, and function/result type adjustments.  It carefully decides when to return an lvalue versus an initializer because later contexts may require an addressable object.

`Attribute_to_gnu` lowers many Ada attributes.  Address/access/code-address cases strip conversions, build descriptors on descriptor targets, mark nested function addresses for trampoline/descriptor handling, and reject C++ methods for `'Access`.  Size/alignment/bounds/length/position attributes inspect GCC type/layout metadata, substitute placeholders with the prefix object, instantiate storage-model loads where needed, and cache unconstrained array parameter bounds in non-optimized code.  Other cases lower min/max with NaN-aware floating behavior, passed-by-reference, component/descriptor size, null parameter, mechanism code, machine/model precision forcing through volatile asm, and dereference of arbitrary addresses.

`Loop_Statement_to_gnu` builds a `LOOP_STMT`, pushes `loop_info`, handles plain, while, and discrete iteration forms, and chooses among canonical optimized do-while, default, shifted, and fallback loop shapes while avoiding overflow at type min/max.  It creates the loop parameter and optional unsigned induction variable, records bounds and variable in `loop_info`, builds the body in its own block, hoists range-check invariants and offset invariants, optionally marks independent iterations as `ivdep`, wraps entry conditions when needed, and pops loop state.

The named return value section collects return-value candidates during `build_return_expr`, prunes candidates referenced by other return expressions or nested functions, enforces one candidate per block nest, and rewrites return/decl/use sites through `finalize_nrv`.  A separate path handles unconstrained return types where the result is allocated on the secondary stack and the `RESULT_DECL` is a pointer-like return vehicle.

`Subprogram_Body_to_gnu` orchestrates function body generation around this per-function state.  It skips generic/eliminated bodies, handles protected subprograms under type annotation, sets body locations, tries to lower eligible thunks directly, allocates a `language_function`, opens the subprogram body, prepares copy-in/copy-out infrastructure, translates declarations and handled statements, installs finalizers, forces cached parameter attribute evaluation at entry, emits copy-out and return records, wraps `main` on SEH targets with an unhandled-exception catch, finalizes body trees, annotates formals, runs NRV rewriting, and either discards an uninlinable external inline body or compiles it.

`Call_to_gnu` first determines formal/result metadata from a direct entity, dereferenced access-to-subprogram, or elaboration attribute.  It elaborates the full profile before trusting the function type, handles stubbed calls by evaluating actuals and raising Program_Error, and may temporarily enter the elaboration procedure at top level.  Actual-parameter lowering stabilizes writable actuals, creates addressable/alias-safe temporaries, emits diagnostics for illegal or questionable by-ref copies, performs atomic loads for input actuals, restores suppressed conversions, handles Ada by-reference formals, component-pointer foreign formals, copy formals, C variadics with promotions/by-ref decisions, and out-only formals whose address side effects must still occur.  After building the call it unpacks copy-in/copy-out records, emits copy-backs and atomic/storage-model stores, handles direct-reference function returns, chooses `INIT_EXPR` versus `MODIFY_EXPR` for target assignment, and packages side-effect statements with returned values using `COMPOUND_EXPR`.

Exception and raise lowering is split between handled sequences, handlers, and explicit raise-error nodes.  `Handled_Sequence_Of_Statements_to_gnu` wraps normal statements in `TRY_CATCH_EXPR` and optional `TRY_FINALLY_EXPR`, then adds at-end cleanup if present.  `Exception_Handler_to_gnu` builds exception choice lists, initializes `EXPTR` and `EXCLN` through EH builtins and `__gnat_begin_handler_v1`, initializes the choice parameter, emits handler statements, and either calls `__gnat_end_handler_v1` directly or installs an `EH_ELSE_EXPR` cleanup for nonlocal exits.  `Raise_Error_to_gnu` builds richer access/range/index/invalid-data raise calls when enabled, records loop-invariant range-check conditions for later loop optimization, and returns either a conditional statement raise or a `NULL_EXPR` expression form.

## State and Data Structures

- Front-end table globals (`Node_Offsets_Ptr`, `Slots_Ptr`, `Next_Node_Ptr`, `Prev_Node_Ptr`, `Elists_Ptr`, `Elmts_Ptr`, `Strings_Ptr`, `String_Chars_Ptr`, `List_Headers_Ptr`, `max_gnat_nodes`) are initialized by `gigi` and then used through GNAT macros from included front-end headers.
- `type_annotate_only` gates almost every executable-code path.  In this mode, statements become empty statement lists and many subexpressions become typed `NULL_EXPR`s, while selected compile-time-known or type-annotation-relevant expressions still elaborate types.
- `gnat_validate_uc_list` and `gnat_compile_time_expr_list` queue delayed validation/annotation work.  This chunk shows initialization/use and release, but unchecked conversion validation itself is defined later in the file.
- `language_function` stores per-current-function Ada state: cached unconstrained array parameter attributes, named return value bitmap, other return expressions, and representative GNAT return node.  Macros `f_parm_attr_cache`, `f_named_ret_val`, `f_other_ret_val`, and `f_gnat_ret` access it via `DECL_STRUCT_FUNCTION(current_function_decl)->language`.
- `stmt_group` and `current_stmt_group` back statement accumulation and scoped cleanup construction.  This chunk calls `start_stmt_group`, `add_stmt`, `add_cleanup`, `end_stmt_group`, etc., but the implementations are outside this line range.
- `elab_info_list` stores generated elaboration procedures and their compilation-unit nodes for delayed compilation in `gigi`.
- Exception state includes `gnu_except_ptr_stack`, `gnu_incoming_exc_ptr`, and runtime decls initialized in `gigi`; `Exception_Handler_to_gnu` mutates `gnu_incoming_exc_ptr` while lowering one handler.
- `gnu_elab_proc_stack` tracks the current elaboration procedure.  `gnu_return_label_stack` and `gnu_return_var_stack` implement copy-in/copy-out return rewriting.
- `range_check_info_d` and `loop_info_d` record loop variables, bounds, OpenMP clauses, pending range-check invariant conditions, and offset invariants.  `gnu_loop_stack` is pushed by `Loop_Statement_to_gnu` and consulted by raise-check and selected-component lowering.
- `gnu_constraint_error_label_stack`, `gnu_storage_error_label_stack`, and `gnu_program_error_label_stack` hold active exception labels for raise handling.  This chunk initializes them and queries labels through `get_exception_label`, whose definition is later.
- `gnu_codes` maps GNAT node kinds to GCC tree codes for simple expressions.  It is initialized by `init_code_table`, declared here and defined later.
- `namespace_map` maps encoded full namespace names to GCC namespace decls for package namespace/debug-info support.
- Runtime/helper decl globals referenced here but declared elsewhere include `malloc_decl`, `free_decl`, `realloc_decl`, `mulv64_decl`, `gnat_raise_decls`, `begin_handler_decl`, `end_handler_decl`, `others_decl`, `all_others_decl`, `main_identifier_node`, `void_ftype`, `ptr_void_ftype`, `except_type_node`, `null_fdesc_node`, and many target/type support nodes from `ada-tree.h` and `gigi.h`.

## Dependencies and Integration Points

- GNAT front-end macros and accessors dominate inputs: `Nkind`, `Ekind`, `Etype`, `Parent`, `Entity`, `First`, `Next`, `Present`, `No`, `Declaration_Node`, `Defining_Entity`, `Actual_Subtype`, `Freeze_Node`, `At_End_Proc`, `Exception_Handlers`, and many Ada semantic predicates.  Correctness depends on prior Ada semantic analysis and expansion.
- GCC tree APIs are the output surface: `build*`, `fold*`, `TREE_*`, `DECL_*`, `TYPE_*`, `BIND_EXPR`, `RETURN_EXPR`, `TRY_CATCH_EXPR`, `CATCH_EXPR`, `ASM_EXPR`, `LOOP_STMT`, `SWITCH_EXPR`, and cgraph/nested-function traversal.
- GNAT-specific GCC interface helpers are heavily used but mostly defined outside this chunk: `gnat_to_gnu_entity`, `gnat_to_gnu_type`, `create_var_decl`, `create_subprog_decl`, `build_binary_op`, `build_unary_op`, `convert`, `unchecked_convert`, `convert_with_check`, `emit_check`, `process_decls`, `process_type`, `begin_subprog_body`, `end_subprog_body`, `rest_of_subprog_body_compilation`, `gnat_pushlevel`, `gnat_poplevel`, `gnat_pushdecl`, `maybe_unconstrained_array`, `maybe_padded_object`, `build_atomic_load`, `build_atomic_store`, and storage-model helpers.
- Target hooks and options influence semantics: descriptor vtables, custom function descriptors, SEH unwind mode, stack checking support, strict aliasing, optimization/debug optimization levels, vectorization, FP widening, alignment caps, and exception-handler mode.
- Runtime ABI dependencies include `__gnat_stack_check`, allocation helpers, overflow multiplication helpers, exception begin/end/parameter hooks, raise-check routines, last chance handler, and unhandled exception handler.
- Diagnostics integrate with GCC diagnostics and option handling for Ada pragmas, `post_error*` helpers, warnings-as-errors controls, `-Winline`, `-Wtrampolines`-related annotations, `No_Dependence` restriction checks, and source-location mapping.

## Risks and Edge Cases

- Location mapping in `gigi` assumes an order isomorphism between GNAT file info and GCC line maps.  A mismatch produces a hard error for too many lines in a previous file.
- `type_annotate_only` deliberately returns placeholders for executable constructs; callers must tolerate `NULL_EXPR` and empty statement lists while still receiving enough type annotation.  Protected subprograms and composite/task object elaboration are explicitly skipped in this mode.
- Address/lvalue decisions are subtle.  `Identifier_to_gnu`, `lvalue_required_p`, and `lvalue_for_aggregate_p` decide whether constants and aggregates are materialized or replaced by initializers.  Wrong classification can lose address identity, force unwanted temporaries, break static-expression contexts, or create invalid constructors for atomic/class-wide/composite objects.
- Attribute lowering touches many layout-sensitive cases: padded types, unconstrained arrays, placeholders, storage models, function descriptors, nested functions, fat/thin/extended pointers, Fortran dimension order, capped double alignment, and floating NaN semantics.  Many cases rely on exact GCC type flags and front-end expansion invariants.
- Loop lowering intentionally selects different forms depending on optimization and overflow risk.  Incorrect min/max reasoning can create nonterminating loops or missed iterations.  Range-check invariant insertion mutates saved conditions later in the loop lowering path and is sensitive to `SAVE_EXPR` placement.
- NRV rewriting walks and mutates body trees, block vars, return expressions, nested functions, and unconstrained return allocations.  It relies on non-addressability, alignment, live-range pruning, and avoiding duplicate tree walks.  The unconstrained-return path creates artificial contexts and mutates `DECL_INITIAL`/`DECL_CONTEXT`, which is inherently fragile.
- Copy-in/copy-out call handling is high risk because it interleaves ABI conventions, by-ref addressability, aliasing, conversion restoration, atomics, storage models, and return-value preservation.  Misordered temporaries can duplicate side effects, copy back too early, violate strict aliasing, or lose a function return before out-parameter copy-back.
- Atomic and volatile-full-access classification differs by Ada version and distinguishes simple versus outer atomic access.  Partial component access rules and Ada 2022 behavior are encoded manually; incorrect parent/prefix scanning can either over-serialize accesses or miss required atomic load/store sequences.
- Exception-handler lowering depends on precise EH builtin semantics and runtime hook contracts.  The code differentiates fall-through-only handlers from handlers that can alter control flow to avoid unnecessary cleanup wrapping; too-conservative or too-permissive classification changes cleanup behavior.
- Several helper declarations are only prototypes in this chunk and are invoked before their definitions.  A reader must inspect later chunks before changing contracts for statement groups, conversions/checks, declaration processing, unchecked conversion validation, location handling, exception labels, thunk generation, and code-table initialization.
- The chunk boundary splits `gnat_to_gnu` inside the binary/logical operator case, so operator overflow/shift/count/final result handling is unresolved here.

## Unresolved Cross-Chunk References

- Statement-group implementation: `start_stmt_group`, `add_stmt`, `add_stmt_force`, `add_stmt_with_node`, `add_stmt_with_node_force`, `add_stmt_list`, `add_cleanup`, `end_stmt_group`, `empty_stmt_list_p`, and `gnat_gimplify_stmt` are declared or used here but defined after this chunk.
- Declaration/type processing: `process_decls`, `process_type`, `elaborate_all_entities`, `process_freeze_entity`, `gnat_to_gnu_entity`, `gnat_to_gnu_type`, and many Ada tree utility routines are outside this visible range.
- Check/conversion support: `emit_check`, `build_unary_op_trapv`, `build_binary_op_trapv`, `convert_with_check`, `addressable_p`, `aliasable_p`, `assoc_to_constructor`, `pos_to_constructor`, and `validate_unchecked_conversion` are referenced here and implemented later or in other files.
- Source-location and diagnostics helpers such as `record_code_position`, `insert_code_for`, `set_expr_location_from_node`, `set_gnu_expr_location_from_node`, `set_end_locus_from_node`, `post_error*`, and `get_exception_label` are used here but defined later in `trans.cc`.
- Thunk support (`maybe_make_gnu_thunk` and callees), namespace/debug-info interactions, and the full `init_code_table` mapping are outside this chunk.
- The remainder of `gnat_to_gnu` after line 7497 must be consulted for final operator lowering, assignments, calls/returns, allocators, control statements, package/task/protected constructs, freeze nodes, checks, and final result post-processing.


### chunk_056f5e02ddb3_0002 lines 7498-11602

# Chunk Research: chunk_056f5e02ddb3_0002

Source: `sources/gcc/gcc/ada/gcc-interface/trans.cc`
Line range: 7498-11602

## Scope

This chunk starts in the closing half of `gnat_to_gnu` and runs through the end of `trans.cc`. It covers Ada expression/statement lowering for many GNAT node kinds, post-translation result normalization, statement-group construction, Ada-specific gimplification hooks, delayed type/entity elaboration, overflow/range conversion checks, addressability/aliasability predicates, aggregate constructor helpers, unchecked-conversion validation, source-location/error-reporting helpers, exception-label lookup, thunk creation, and `gnu_codes` initialization.

Because the range begins at line 7498, some local variables and earlier `switch` cases in `gnat_to_gnu` are cross-chunk context. The visible code uses existing locals such as `gnat_node`, `kind`, `gnu_result`, `gnu_result_type`, `gnu_lhs`, `gnu_rhs`, `gnu_expr`, `gnu_type`, `saved_location`, `went_into_elab_proc`, and state stacks defined before this slice.

## APIs And Entry Points

Visible externally callable functions:

- `gnat_to_gnu_external(Node_Id)`: translates an external GNAT expression in a disposable fake local scope, suppressing imported source locations.
- Statement-group API: `start_stmt_group`, `add_stmt`, `add_stmt_force`, `add_stmt_with_node`, `add_stmt_with_node_force`, `add_decl_expr`, `set_block_for_group`, `end_stmt_group`.
- `mark_visited(tree)`: marks trees and type sizes as already gimplified/visited for global declarations.
- `gnat_gimplify_expr(tree *, gimple_seq *, gimple_seq *)`: Ada language hook for expression gimplification.
- `process_type(Entity_Id)`: handles delayed or immediate type elaboration, dummy types, pointer update, and concurrent-record completion.
- `Sloc_to_locus(Source_Ptr, location_t *, bool, const_tree)`: maps GNAT source locations to GCC `location_t`.
- `renaming_from_instantiation_p(Node_Id)`: debug-info filter for generated generic-instantiation renamings.
- Error reporting helpers: `post_error`, `post_error_ne`, `post_error_ne_num`, `post_error_ne_tree`, `post_error_ne_tree_2`.
- `get_exception_label(char)`: returns the current local exception label for constraint/storage/program error.

Static helper APIs defined in this chunk:

- Statement/code-position helpers: `empty_stmt_list_p`, `record_code_position`, `insert_code_for`, `add_cleanup`, `stmt_group_may_fallthru`, `add_stmt_list`, `build_stmt_group`.
- Gimplification helper: `gnat_gimplify_stmt`.
- Type-annotation traversal: `elaborate_all_entities_for_package`, `elaborate_all_entities`.
- Freeze/declaration handling: `process_freeze_entity`, `process_decls`.
- Checked arithmetic/conversion: `build_unary_op_trapv`, `build_binary_op_trapv`, `emit_check`, `convert_with_check`.
- Addressing predicates: `addressable_p`, `aliasable_p`.
- Aggregate constructors: `extract_values`, `assoc_to_constructor`, `pos_to_constructor`.
- Validation/location/thunk helpers: `validate_unchecked_conversion`, `set_expr_location_from_node`, `set_gnu_expr_location_from_node`, `set_end_locus_from_node`, `get_elaboration_procedure`, `get_controlling_type`, `use_alias_for_thunk_p`, `make_alias_for_thunk`, `make_covariant_thunk`, `maybe_make_gnu_thunk`, `init_code_table`.

## `gnat_to_gnu` Visible Control Flow

The opening lines finish binary-operator lowering:

- Comparisons normalize unconstrained arrays with `maybe_unconstrained_array` and possibly convert character types through `maybe_character_type`.
- Rotate and arithmetic-shift counts are adjusted when `Shift_Count_OK` is false.
- Logical right shifts and arithmetic right shifts select unsigned or signed operand types as required by GCC shift semantics, preserving constant overflow state when conversions would otherwise force an explicit `Constraint_Error`.
- Integer add/sub/mul use `build_binary_op_trapv` when `Do_Overflow_Check` is active.
- Unsigned non-power-of-two modulo may lower to `fast_modulo_reduction` when not optimizing for size and precision fits a word.
- Other binary operations use `build_binary_op`, with `input_location` temporarily restored to allow location annotation during tree construction.
- Logical shifts with unchecked counts wrap the result in a conditional returning zero when the count is too large.

Expression cases covered here include:

- `N_If_Expression`: lowers to `build_cond_expr`.
- Unary plus/minus/abs/not: unary plus returns the operand; modular `not` is `BIT_NOT_EXPR`; boolean `not`, negation, and abs use `gnu_codes`, with overflow trapping for integer negation/abs.
- `N_Allocator`: derives designated type and optional qualified initializer, handles unconstrained arrays and tagged type usage, chooses thin-pointer result type for constrained array subtypes with bounds when appropriate, then returns `build_allocator`.

Statement and declaration cases covered here include:

- Labels, null statements, assignments, if/case/loop/block/exit/return/goto.
- Subprogram declarations/bodies/calls, package declarations/specs/bodies, use clauses, task/protected declarations, compilation units/subunits/body stubs/with clauses.
- Exception handling nodes, push/pop local exception label nodes, generic nodes that have no codegen work, representation clauses, inline assembly code statements, added marker nodes, expression-with-actions, freeze nodes, itype references, free statements, explicit raise nodes, unchecked-conversion validation nodes, and type-annotation-only specification/concat/component nodes.

The assignment path has several important branches:

- Function-call RHS is delegated to `Call_to_gnu` with possible atomic/storage-model access information.
- Non-call RHS may use a `memset` optimization for single aggregate array assignment, after finding the innermost scalar value.
- Atomic stores use `build_load_modify_store` or `build_atomic_store`.
- Storage-model stores use `build_storage_model_store`, possibly with an actual designated subtype size.
- Storage-model loads on RHS can have their temporary elided by rewriting the load call destination to the LHS address.
- Initialization uses `INIT_EXPR` when control/finalization action flags indicate initialization; otherwise `MODIFY_EXPR`.
- Potentially overlapping regular array assignment lowers to `memmove` unless bit-packed or front-end overlap checks prove direction safety.
- Large aggregate assignment records a `System.Memory_Copy` dependency restriction check.

The return path handles:

- Copy-in/copy-out return object selection via `gnu_return_var_stack`.
- Direct-reference returns, including optional allocation on a storage pool and named-return-value bitmap recording.
- Invisible-reference returns by manually assigning through the returned pointer and avoiding a self-copy from `__builtin_return_slot`.
- Return-label lowering to `GOTO_EXPR`, preserving source returns in non-optimized builds.
- Direct `build_return_expr` when no return label is active.

Post-switch normalization in `gnat_to_gnu`:

- Checks `No_Elaboration_Code` restrictions when a non-empty statement is produced in the elaboration procedure.
- Restores `current_function_decl` if translation temporarily entered the elaboration procedure.
- In non-optimized builds, rewrites boolean rvalue references into `B != false` for better debug locations.
- Sets expression and end locations except for simple reusable references and selected `_Tag` components.
- Returns immediately for void result types.
- Replaces overflowed integer constants with a warning plus a `NULL_EXPR` that raises `Constraint_Error`.
- Protects side-effecting unconstrained or placeholder-sized results with `gnat_protect_expr` before conversions.
- Applies a complex conversion policy for LHS/actual parameters, unchecked conversions, labels/fields/errors, variable-size function return slots, unconstrained-array access attributes, and ordinary result-type conversion.
- Strips redundant `NOP_EXPR`/`NON_LVALUE_EXPR` wrappers.

## Statement Groups And Deferred Code

Statement groups are maintained by `current_stmt_group` and a `stmt_group_free_list`. A group contains a statement list, optional `BLOCK`, and optional cleanup list.

- `start_stmt_group` allocates or reuses a `stmt_group`, links it to the previous current group, and clears its fields.
- `add_stmt` and `add_stmt_force` append to the current list, with the latter preserving even side-effect-free statements.
- `add_stmt_with_node` variants add source locations before appending.
- `add_decl_expr` emits declaration statements unless the declaration is external/global or irrelevant, marks global size/init trees visited to avoid sharing with subprogram gimplification, fixes invalid attached initializers by generating explicit `INIT_EXPR`, and records large aggregate memory-copy dependence.
- `add_cleanup` stores cleanup code, with special single-entry handling for `EH_ELSE_EXPR`.
- `end_stmt_group` builds `TRY_FINALLY_EXPR` around cleanups, wraps with `BIND_EXPR` when a block is present, pops the group, and recycles it.
- `record_code_position` emits a placeholder `STMT_STMT` and saves it on the GNAT node.
- `insert_code_for` later translates a deferred node and installs non-empty code into the saved placeholder.

`process_decls` uses two declaration passes. Pass 1 handles non-bodies, recurses into package specs and freeze-node actions, records package-body positions when their specs have freeze nodes, and elaborates body-as-spec entities. Pass 2 emits deferred subprogram/task/protected bodies and subprogram renamings, and recurses back into package specs/freeze actions for deferred content.

## Gimplification

`gnat_gimplify_expr` handles Ada-specific trees before generic gimplification:

- Dispatches Ada statement wrappers to `gnat_gimplify_stmt`.
- Converts addresses of constant constructors to static constant definitions.
- Rewrites address-taking around atomic-load calls to avoid unwanted temporaries.
- Gimplifies RM bounds for scalar `DECL_EXPR` declarations.
- Lowers `NULL_EXPR` by producing either a null dereference for aggregate/unconstrained-array types or a suppressed-warning temporary for scalar types, while still gimplifying the raise expression.
- Propagates `TREE_NO_WARNING` through `SAVE_EXPR`.
- Lowers `LOAD_EXPR` storage-model loads by creating an addressable temporary and rewriting the load call destination.
- Forces a temporary for view-converting aggregate constructors/calls to scalar types.
- Collapses `UNCONSTRAINED_ARRAY_REF` to its operand when gimplified for side effects.

`gnat_gimplify_stmt` lowers:

- `STMT_STMT` placeholders to their stored statement.
- `LOOP_STMT` to labels, conditional gotos, body, updates, and loop optimization annotations (`ivdep`, unroll, no-vector/vector).
- `EXIT_STMT` to a goto to the loop label, optionally conditional.

## Type And Entity Elaboration

`elaborate_all_entities_for_package` and `elaborate_all_entities` are type-annotation-only routines for ASIS/DDA. They recursively force references to public, non-internal, frozen entities in withed packages, avoid repeated unit processing through `present_gnu_tree`, skip generic/formal/body/intrinsic/operator/itype/named-number entities, and handle generic package bodies by elaborating their context if available.

`process_freeze_entity` handles a freeze node:

- Package freeze nodes trigger insertion of deferred package body code.
- Class-wide types, interface alias subprograms, and subprogram bodies are ignored.
- Existing completed trees are accepted only for subprograms/types already legitimately elaborated or concurrent type interactions.
- Dummy type mappings for delayed types are cleared before real elaboration.
- Full views and underlying full views are elaborated for incomplete/private types, with alignment/size back-annotations copied to the partial view.
- Root class-wide type mappings are refreshed to the new type.
- Pointers and profiles that reference dummy types are updated; Taft amendment types are marked used.

`process_type` is the declaration-time companion:

- If a freeze node is present, it elaborates dependent expressions, creates and saves a dummy type stub if needed, and maps full views to that dummy as appropriate.
- If no freeze node is present, it replaces a saved dummy type with a real type declaration and updates pointers.
- Concurrent record completions also update the corresponding concurrent type mapping and existing pointers.

## Checked Arithmetic And Conversion

`build_unary_op_trapv` protects the operand, builds negation/abs, and emits a `Constraint_Error` check for signed minimum negation/abs and unsigned negation of the minimum value. Unsigned abs has no overflow path.

`build_binary_op_trapv` protects operands, prefers constants on the RHS for commutative operations, folds constant results early, then either:

- Uses GCC internal overflow functions (`IFN_ADD_OVERFLOW`, `IFN_SUB_OVERFLOW`, `IFN_MUL_OVERFLOW`) for fully dynamic operands.
- Calls runtime 64-bit/128-bit multiplication helpers on smaller-word targets and records arithmetic runtime dependence.
- Exposes simple bound comparisons for one-constant add/sub/mul so later optimization can simplify or remove checks.

`emit_check` returns a `COND_EXPR` that raises `Constraint_Error` when the condition is true, otherwise yields the original expression. The raising branch supplies a zero value of the expression type after the call so the tree remains typed.

`convert_with_check` handles checked conversions:

- Fast path for unchecked integral-to-integral conversion.
- Narrows the input base type when using the nominal base mode would pessimize code generation.
- Performs overflow checks against base-type bounds, with careful signed/unsigned bound conversions and NaN/Inf-safe floating comparisons.
- Implements Ada float-to-integer rounding by adding/subtracting the predecessor of one half using a calculation type chosen for excess precision behavior.
- Handles integer types with actual bounds and `UNCONSTRAINED_ARRAY_REF` through `unchecked_convert`.
- Records `System.Gcc` dependence for wide integer/float conversion libgcc helpers.

## Addressability And Aliasing

`addressable_p` decides whether a tree can be directly addressed, optionally as `gnu_type` and optionally in compiler-generated code:

- Rejects integral and record cases where the actual object form is too small/large for the expected indirect access.
- Accepts declarations, indirect/unconstrained-array references, constants, static constructors, and rvalue expressions that will be materialized by the middle end.
- Recurses through compound/conditional/component/array/real-imag/nop/aggregate conversions.
- For `COMPONENT_REF`, rejects bitfields and insufficiently aligned fields unless padding records, non-strict-alignment internal fields, or compiler-generated code allow it.
- For `VIEW_CONVERT_EXPR`, accepts only mode/alignment-compatible conversions or BLKmode/tagged-compatible cases, and only if the inner expression is addressable.

`aliasable_p` checks whether a referenced expression can be passed by reference as `gnu_type` without violating strict aliasing. It strips a top-level view conversion, temporarily forces `flag_strict_aliasing` on so alias-set queries are meaningful, and accepts alias set 0, equal sets, or source alias-set subset of target.

## Aggregate Constructors

`extract_values` filters a field-association list for a target record type, recursively fills internal records, matches fields by exact `FIELD_DECL` or by matching names for record subtypes, marks used association entries with `TREE_ADDRESSABLE`, and builds a constructor.

`assoc_to_constructor` converts GNAT record aggregate component associations into a GCC constructor:

- Assumes one component selector per association.
- Ignores discriminants represented by parent tagged subtype fields and discriminants of unchecked unions.
- Converts each component value to the field type.
- Uses `extract_values` to reorder and nest values for the target record type.
- In checking builds, verifies every association was consumed.

`pos_to_constructor` converts positional array aggregate expressions into constructors, recursing for multidimensional array aggregates, skipping unconstrained-array type conversions to avoid memory spills, converting each element to the array element type, and incrementing the constructor index from the domain minimum.

## Unchecked Conversion Validation

`validate_unchecked_conversion` warns under strict aliasing when unchecked conversion produces:

- A normal pointer whose target alias set conflicts with the source designated type, unless the target pointer can alias all.
- A fat pointer whose designated target alias set conflicts with the source fat pointer designated type.

The pointer warning suggests `-fno-strict-aliasing` or `pragma No_Strict_Aliasing`; the fat-pointer warning only suggests the switch because the code comments state there is no mitigation mechanism for that case.

## Source Locations And Diagnostics

`Sloc_to_locus` maps GNAT source pointers to GCC line-map positions, using builtins location for standard nodes, clamping source-reference line zero to line one, optionally clearing columns, and recording generic instance mapping in `decl_to_instance_map`.

`set_expr_location_from_node` filters out actual subtype defining identifiers and generic-instantiation renaming identifiers to avoid poor debug stepping, then sets an expression location.

`set_gnu_expr_location_from_node` avoids setting locations on reusable reference nodes or nodes that already have locations, recurses into the value side of `COMPOUND_EXPR`, and also tries `set_end_locus_from_node`.

`set_end_locus_from_node` maps end labels for package bodies, subprogram bodies, block statements, and package declarations to either `BLOCK_SOURCE_END_LOCATION` or `function_end_locus`.

The `post_error*` helpers adapt C strings and optional entity/numeric/tree substitutions into GNAT `Error_Msg_*` calls. `post_error_ne_tree` conditionally includes `{...}` or `[...]` message fragments depending on whether the supplied GCC tree is an integer constant.

## Exception Labels

The visible exception-label machinery maintains three stacks:

- `gnu_constraint_error_label_stack`
- `gnu_storage_error_label_stack`
- `gnu_program_error_label_stack`

`gnat_to_gnu` push/pop nodes mutate these stacks. Pop nodes warn via `Warn_If_No_Local_Raise` if a present label was never used and no exception propagation is active. `get_exception_label` returns the current label for a raise kind or `Empty`.

## Thunk Generation

The thunk helpers lower Ada dispatching/interface thunks to GCC cgraph thunks when the thunk fits GCC's C++-oriented model.

- `get_controlling_type` derives the controlling base type from a dispatching subprogram's first formal, unwrapping access and concurrent types.
- `use_alias_for_thunk_p` asks the target hook whether a local alias should be created, excluding external, one-only, and nested-function targets.
- `make_alias_for_thunk` creates a same-body local alias with an internal `LTHUNK` label and copied arguments.
- `make_covariant_thunk` creates the local covariant thunk declaration, copying argument/result nodes and language/context flags.
- `maybe_make_gnu_thunk` rejects multi-controlling thunks, incompatible local static-chain contexts, and covariant variable-offset thunks. It computes interface displacement as fixed, virtual dispatch-table, or indirect object offset; aliases zero fixed-offset thunks directly to the target; adjusts external invisible-reference result declarations; reconciles CICO canonical return types; optionally creates a local target alias; splits covariant thunks into a covariant part followed by a `this` thunk; and calls `cgraph_node::create_thunk`.

Thunk state includes the GTY-marked `thunk_labelno` counter used for generated alias labels.

## Global/Shared State

Important mutable state touched in this chunk:

- `current_function_decl`, temporarily set to the elaboration procedure by `gnat_to_gnu_external` and restored after `gnat_to_gnu`.
- `force_global`, saved/restored by external translation.
- Statement group stack/free list: `current_stmt_group`, `stmt_group_free_list`.
- GNAT-to-GCC tree correspondence table through `save_gnu_tree`, `get_gnu_tree`, and `present_gnu_tree`.
- Exception label stacks for local raise targets.
- Return-state stacks/bitmaps in return lowering: `gnu_return_label_stack`, `gnu_return_var_stack`, `f_named_ret_val`, `f_gnat_ret`.
- `input_location`, adjusted before complex binary operation building and used in many GCC tree builders.
- Debug/line-map state: `line_table`, `file_map`, `decl_to_instance_map`.
- Runtime restriction checks via `Check_Restriction_No_Dependence_On_System`.
- Strict-aliasing global flag is temporarily overridden inside `aliasable_p`.
- `gnu_codes` table is filled by `init_code_table`.

## Dependencies

This chunk depends heavily on:

- GCC tree-building and middle-end APIs: `build1`, `build2`, `build3`, `build5`, `fold_build*`, `build_call_expr`, `build_call_n_expr`, `build_call_expr_internal_loc`, `build_decl`, `append_to_statement_list`, `gimplify_and_add`, `gimplify_one_sizepos`, cgraph alias/thunk APIs, line-map APIs, alias-set APIs.
- Ada/GNAT semantic accessors and predicates: `Nkind`, `Ekind`, `Etype`, `Underlying_Type`, `Base_Type`, `Freeze_Node`, `Defining_Entity`, `Specification`, `Declarations`, `Actions`, `Present`, `No`, `Is_*`, `Has_*`, `Do_*`, `Storage_Pool`, `Procedure_To_Call`, `Actual_Designated_Subtype`, `First/Next` list traversal helpers, and many entity/category predicates.
- Earlier/later local helpers outside this chunk: `build_allocator`, `Call_to_gnu`, `maybe_unconstrained_array`, `gnat_to_gnu_entity`, `gnat_to_gnu_type`, `Subprogram_Body_to_gnu`, `Compilation_Unit_to_gnu`, `Case_Statement_to_gnu`, `Loop_Statement_to_gnu`, `Handled_Sequence_Of_Statements_to_gnu`, `Exception_Handler_to_gnu`, `Raise_Error_to_gnu`, `build_storage_model_store`, `build_atomic_store`, `build_load_modify_store`, `build_call_alloc_dealloc`, `gnat_protect_expr`, `convert`, `unchecked_convert`, `maybe_padded_object`, `used_types_insert`, `update_pointer_to`, `update_profiles_with`, and many type-layout helpers/macros.
- Runtime declarations and builtins: `BUILT_IN_MEMSET`, `BUILT_IN_MEMMOVE`, `reraise_zcx_decl`, arithmetic overflow runtime decls (`mulv64_decl`, `uns_mulv64_decl`, `mulv128_decl`, `uns_mulv128_decl`), and exception raise builders.

## Risks And Edge Cases

- The line range starts mid-function. Correct interpretation of operator lowering depends on initialization of `code`, `gnu_max_shift`, `ignore_lhs_overflow`, and the earlier switch cases.
- Assignment lowering has many mutually exclusive paths. Storage-model loads/stores, atomics, `memset`, `memmove`, initialization-vs-assignment, and finalization-control flags must remain ordered; changing order can alter volatile/atomic behavior or copy too much data.
- Unconstrained arrays and self-referential padded records are repeatedly special-cased. Removing protection/conversion exceptions can introduce duplicate side effects, wrong bounds, oversized copies, or lost return-slot optimization.
- `process_decls`, `process_freeze_entity`, and `process_type` rely on delayed elaboration invariants enforced by the front end. Prematurely elaborating bodies/types can cause duplicate code, stale dummy pointer types, or link failures for subprogram declarations with freeze nodes.
- `add_decl_expr` deliberately marks global/external declaration size/init trees visited. Failing to do so can share size expressions with subprograms and break gimplification/lifetime assumptions.
- `build_binary_op_trapv` assumes integer precision is a power of two and chooses runtime helper calls for wide multiplies based on `BITS_PER_WORD`; target changes can affect both correctness and runtime dependency restrictions.
- `convert_with_check` has delicate FP rounding and NaN/Inf handling. Simplifying the comparisons or constants can violate Ada rounding/check semantics.
- `addressable_p` encodes Ada-vs-C addressability differences and target alignment quirks. Over-accepting can produce invalid addresses for bitfields/misaligned components; over-rejecting can introduce unnecessary temporaries or break by-reference calling.
- `aliasable_p` temporarily mutates global `flag_strict_aliasing`. It must restore the flag on all paths.
- `validate_unchecked_conversion` warnings depend on alias-set consistency for normal and fat pointers. Fat pointer designated-type extraction uses field layout assumptions.
- Location-setting deliberately avoids some generated identifiers. Overzealous source locations can degrade debugging and coverage; missing locations can reduce diagnostics/debug quality.
- Thunk generation relies on GCC cgraph restrictions, Ada interface-tag layout, CICO canonical type compatibility, external invisible-reference ABI adjustments, and static-chain context identity. Unsupported thunks must return false so the GNAT/runtime thunk path can handle them.

## Unresolved Cross-Chunk References

- Start of `gnat_to_gnu`, including local variable setup, earlier GNAT node cases, and the enclosing switch entry, is outside this chunk.
- Definitions of the custom tree codes/macros used here (`LOOP_STMT`, `EXIT_STMT`, `STMT_STMT`, `LOAD_EXPR`, `UNCONSTRAINED_ARRAY_REF`, `TYPE_*` Ada flags) are outside this chunk.
- The construction of `gnu_elab_proc_stack`, statement-group initialization, exception-label stacks, return-label stacks, and global flags is outside this chunk.
- The fallback path when `maybe_make_gnu_thunk` returns false is outside this chunk.
- The callers of `convert_with_check`, `addressable_p`, `aliasable_p`, constructor helpers, and `validate_unchecked_conversion` are partly or wholly in earlier chunks.
- The generated include `gt-ada-trans.h` at the end contains GTY/GC metadata generated outside the source body.

