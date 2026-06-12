# Research: sources/gcc/gcc/cp/decl.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0aa5d6f20c66_0001: lines 1-7952
- chunk_915fd439163f_0002: lines 7953-16159
- chunk_a20e618e49ba_0003: lines 16160-21385

## Synthesized Findings

### chunk_0aa5d6f20c66_0001 lines 1-7952

# Chunk Research: chunk_0aa5d6f20c66_0001

Source path: `sources/gcc/gcc/cp/decl.cc`  
Line range: 1-7952

## Scope

This chunk is the opening third of GCC's C++ front-end declaration processor. It establishes file-level declaration state, scope/label bookkeeping, redeclaration matching and merging, switch/case label validation, dependent typename construction, C++ built-in type/function setup, anonymous aggregate repair, top-level declaration entry, early variable initialization checks, array sizing/layout helpers, and the beginning of aggregate initializer reshaping.

The chunk ends inside `reshape_init_class`, before the full aggregate reshaping pipeline and `check_initializer`/`cp_finish_decl` logic that consume many of these helpers.

## APIs and Entry Points

- `current_tmpl_spec_kind(int n_class_scopes)` classifies the current template declaration context as explicit instantiation, explicit specialization, ordinary template, non-template, or one of several invalid header-count forms. It walks `current_binding_level` template-parameter scopes and consults `processing_explicit_instantiation`.
- `finish_scope()` is a thin public wrapper around `poplevel(0, 0, 0)`.
- `poplevel(int keep, int reverse, int functionbody)` exits a binding level, creates/debug-links `BLOCK` nodes, emits unused-variable diagnostics, pops identifier bindings, restores shadowed type values, handles function-body labels, wraps cleanup levels in `BIND_EXPR`, and installs the completed block on the surrounding scope or current function.
- `wrapup_namespace_globals()` scans `static_decls`, warns for undefined internal functions, errors for odr-used inline variables without definitions, clears the vector, and calls `wrapup_global_declarations`.
- `create_implicit_typedef`, `determine_local_discriminator`, `record_builtin_type`, `build_typename_type`, `make_typename_type`, and `make_unbound_class_template[_raw]` provide type-declaration and dependent-type construction utilities used throughout the parser/semantic front end.
- Redeclaration-facing APIs include `fns_correspond`, `decls_match`, `maybe_version_functions`, `warn_extern_redeclared_static`, `validate_constexpr_redeclaration`, `merge_default_template_args`, `merge_decl_arguments`, and the central `duplicate_decls`.
- Label/goto APIs include `lookup_label`, `mark_label_addressed`, `declare_local_label`, `define_label`, `check_goto`, and `check_omp_return`.
- Switch APIs include `push_switch`, `pop_switch`, `note_break_stmt`, `note_iteration_stmt_body_start`, `note_iteration_stmt_body_end`, and `finish_case_label`.
- Initialization/declaration APIs include `check_tag_decl`, `shadow_tag`, `groktypename`, `start_decl`, `start_decl_1`, `do_aggregate_paren_init`, `check_array_designated_initializer`, `maybe_commonize_var`, `check_for_uninitialized_const_var`, `next_aggregate_field`, `next_subobject_field`, and `is_direct_enum_init`.

## Control Flow

### Scope Exit and Label Finalization

`poplevel` is the main scope-exit path for non-class/non-namespace binding levels. Its flow is:

1. Normalize cleanup/function-body handling and decide whether a `BLOCK` is required.
2. Traverse `named_labels` through `poplevel_named_label_1` for normal non-functionbody scope exits so unresolved and resolved goto constraints move outward.
3. Reverse declaration order if requested, create a `BLOCK`, attach subblocks, and emit unused-variable or unused-but-set diagnostics for local declarations.
4. Pop local bindings and local labels, restore shadowed type bindings, and scrub `TREE_LIST` overload wrappers and undeduced `auto` decls from debug-visible block vars.
5. If exiting a function body, call `pop_labels` to sort labels, attach them to the function block, diagnose undefined labels, and warn for unused labels.
6. For cleanup scopes, build a `BIND_EXPR` around the saved statement list and restart so nested cleanup levels are silently popped.

`pop_labels` additionally walks the saved function tree when `flag_auto_var_init` requires backward-goto adjustment across vacuous initializers. That uses `adjust_backward_gotos`, `adjust_backward_goto`, and `maybe_add_deferred_init_calls` to rewrite label targets to artificial labels in an `if (0)` wrapper containing `.DEFERRED_INIT` calls.

### Redeclaration Matching and Merging

`decls_match` is the predicate layer. It compares same-kind declarations, with special handling for functions, templates, builtin C-library compatibility, deduced return types, member ref-qualifiers, trailing requires clauses, extern "C" namespace matching, function multiversioning, and variable/type redeclaration comparisons.

`duplicate_decls` is the mutation layer. Its broad flow is:

1. Compute `types_match` with `decls_match`; abort on `error_mark_node` types.
2. Handle undeclared builtin conflicts, hidden anticipated builtins, builtin type repair for placeholder struct pointer types, and builtin overriding/shadowing diagnostics.
3. Reject different-entity redeclarations unless language rules allow overload/template coexistence, implicit typedef coexistence, namespace alias handling, or function-template overloading.
4. Diagnose non-matching same-context declarations, OMP declare-reduction redeclarations, template specialization/instantiation coexistence, versioned declarations, and ordinary redefinition/redeclaration errors.
5. Validate constexpr/consteval consistency, module redeclaration/export rules, extern-to-static transitions, exception specifications, default arguments, friend default-argument restrictions, contracts, attributes, visibility, target/optimization options, TLS, comdat/weak state, template info, friend context, virtual/function flags, and variable initialization flags.
6. Copy selected fields from `newdecl` onto `olddecl` via type-specific `memcpy`, preserving UID and symtab node mappings, then remove stale symtab/constraints/contracts/module data from `newdecl` and `ggc_free` it.

This function is deliberately stateful and destructive: on success callers must keep using `olddecl`.

### Goto, Labels, and Switch Cases

Labels are tracked in a per-function `named_labels` hash table keyed by identifier. `lookup_label_1` creates `LABEL_DECL`s and supports GNU local-label shadowing through an `outer` chain. `define_label` marks a label as defined, captures its binding level and in-scope names, and replays deferred checks for forward gotos.

Jump safety splits into two classes:

- `decl_jump_unsafe` reports declarations that make a jump ill-formed, such as automatic variables with nontrivial initialization or variably modified type.
- `decl_instrument_init_bypass_p` reports automatic variables with vacuous initialization that are only relevant when `flag_auto_var_init` instrumentation must not be bypassed.

`check_previous_goto_1` validates a forward goto or case-label entry against current scopes, detecting skipped unsafe declarations, entering try/catch/OpenMP/transaction/constexpr-if/consteval-if/statement-expression scopes, and computed-goto cleanup risks. It can also move a `CASE_LABEL_EXPR` or retarget goto label pointers through `maybe_add_deferred_init_calls` when vacuous initializers need instrumentation. `check_goto_1` handles newly seen jumps to already-defined labels and stores deferred uses for undefined labels.

Switch processing uses a lightweight `cp_switch` stack. `push_switch` allocates a switch record with a splay tree of cases. `finish_case_label` performs template deferral, switch-goto checks, case constant conversion, duplicate/range insertion via `c_add_case_label`, and cleanup-boundary invalidation. `pop_switch` emits switch warnings, annotates fallthrough metadata, normalizes lowered bit-field enum switch types, deletes the case tree, and pops the stack.

### C++ Front-End Initialization

`cxx_init_decl_processing` initializes the global namespace and translation unit declaration, standard namespace, language-name state, common nodes/builtins, C++ front-end builtins, global vectors (`static_decls`, `keyed_classes`), exception-spec nodes, vtable-related types, ABI namespace, unknown placeholder types, operator new/delete variants, nullptr type, pure-virtual abort function, class/RTTI/template/exception/contracts/modules/reflection subsystems, `__FUNCTION__` factory hook, EH cleanup state, and cache-line interference parameters.

Operator new/delete setup is factored through `cxx_init_operator_new_delete_decls`, `cxx_build_operator_new`, `cxx_build_operator_delete`, `push_cp_library_fn`, and library-function builders. Aligned and sized deallocation variants are conditionally generated from dialect/options.

### Declaration Start and Early Initialization

`start_decl` converts parser declarator/specifier state into a declaration via `grokdeclarator`, pushes any qualifying scope, rejects invalid initialized typedefs and some contracts-on-auto-return cases, applies attributes while preserving the original `DECL_INITIAL`, handles dllimport definitions and pragma weak, reconciles out-of-class static data/member function definitions with class members via `duplicate_decls`, marks explicit specializations, pushes declarations into ordinary/template lookup, marks implicit static const namespace variables, diagnoses C++23-only static/thread_local declarations in constexpr functions, and calls `start_decl_1` for non-template variables.

`start_decl_1` validates initializer/completeness constraints for variables and aggregate definitions, reapplies cv-qualifiers after late completion, gives missing-header hints for incomplete types, and may push a cleanup level once type completeness reveals destructor needs.

`grok_reference_init` handles reference initializers: missing initializer diagnostics, C++20 aggregate parenthesized initialization, compound-expression conversion of TREE_LIST initializers, array-to-pointer decay for non-array references, array bound completion for reference-to-array initializers, and final `initialize_reference` conversion.

### Aggregate and Array Initializer Helpers

`check_array_designated_initializer` rejects GNU-style identifier designators for arrays and permits only trivial numeric C99 designators matching the current index. `maybe_deduce_size_from_array_init` completes unknown-bound arrays from brace/string initializers, checks unsupported designators before middle-end exposure, handles dependent initializers by deferring, updates qualifiers/layout, and syncs template result types.

`layout_var_decl` completes non-extern variable types, lays out decls, diagnoses unknown or nonconstant storage sizes, and adjusts decl size for flexible array member initializers in records/unions.

`maybe_commonize_var` applies COMDAT/common/internal fallback linkage for function-local statics in vague-linkage contexts and inline variables, warning when weak support is missing and initialized copies cannot be merged.

`check_for_uninitialized_const_var` enforces initialization requirements for const objects and pre-C++20 constexpr contexts, with class-specific notes about default constructors and uninitialized fields.

Initializer reshaping begins with `reshape_iter`, `next_aggregate_field`, `next_subobject_field`, `is_direct_enum_init`, `cp_maybe_split_raw_data`, `consume_init`, `reshape_init_array_1`, `reshape_init_array`, `reshape_init_vector`, `reshape_single_init`, and the first part of `reshape_init_class`. The array/vector path recursively reshapes elements through `reshape_init_r`, handles `RAW_DATA_CST` splitting/reuse, annotates designated initializers, preserves constantness, and stops carefully on invalid non-consuming initializers. The class path starts member/base iteration, handles C++20 designators, anonymous aggregate member routing, pack-expansion fields, and direct-designated member initialization, but continues in the next chunk.

## State and Data Structures

- Global tree slots and vectors: `cp_global_trees`, `static_aggregates`, `tls_aggregates`, `dynamic_initializers`, `integer_two_node`, `static_decls`, and `keyed_classes`.
- Label structures: `named_label_fwd_direct_goto`, `named_label_bck_direct_goto`, `named_label_use_entry`, and `named_label_entry`; these hold label definitions, deferred uses, unsafe-decl vectors, computed-goto cleanup lists, OpenMP/scope-entry flags, and retargetable direct-goto pointers.
- Scope state: `function_depth`, `flag_noexcept_type`, `deprecated_state`, `incomplete_vars`, `current_binding_level`, `current_function_decl`, `current_namespace`, and per-binding fields such as `names`, `blocks`, `type_shadowed`, `kind`, `keep`, and `more_cleanups_ok`.
- Redeclaration state is mostly embedded in `tree` declaration fields: `DECL_LANG_SPECIFIC`, `DECL_TEMPLATE_INFO`, `DECL_INITIAL`, `DECL_ARGUMENTS`, `DECL_RESULT`, visibility, TLS, comdat, inline, constexpr/consteval, constraints, contracts, module flags, symtab node pointers, and target/optimization options.
- `local_entities` tracks function-scope discriminator assignment as `{decl,name}` pairs.
- `switch_stack` is an unmanaged function-local lifetime stack of `cp_switch` records with splay-tree case maps.
- `typename_htab` interns dependent `TYPENAME_TYPE` nodes by context/fullname/tag.
- `reshape_iter` tracks current/end constructor element pointers and partial `RAW_DATA_CST` offset for recursive initializer reshaping.

## Dependencies

This chunk relies heavily on GCC C++ front-end infrastructure from included headers:

- Tree and declaration manipulation from `tree`, `cp-tree.h`, `decl.h`, `stor-layout.h`, `tree-iterator.h`, and `varasm.h`.
- Name lookup and binding helpers such as `pushdecl`, `maybe_push_decl`, `pop_local_binding`, `set_global_binding`, `lookup_member`, `lookup_field`, `get_class_binding`, `push_scope`, `begin_scope`, `leave_scope`, namespace push/pop helpers, and template lookup helpers.
- Template/concepts helpers such as `template_heads_equivalent_p`, `comp_template_parms`, `maybe_substitute_reqs_for`, `get_constraints`, `equivalently_constrained`, `uses_outer_template_parms_in_constraints`, `lookup_template_class`, and `make_template_placeholder`.
- Diagnostics and policy flags from `diagnostic-*`, `intl.h`, `flags.h`, options, `warning_at`, `permerror`, `pedwarn`, `inform`, `error_at`, `sorry`, and `auto_diagnostic_group`.
- Symbol table and codegen state from `cgraph`, `symtab_node`, `varpool_node`, `make_decl_rtl`, `wrapup_global_declarations`, `comdat_linkage`, and builtin registration.
- OpenMP/transaction/exception/contracts/modules/reflection/coroutine subsystems through flags and initialization calls.
- Initializer reshaping depends on `reshape_init_r`, which is only forward-declared in this chunk and defined after the line range.

## Risks and Edge Cases

- `duplicate_decls` is high risk: it mutates both declarations, copies raw tree memory, preserves selected side structures manually, removes symtab entries, and frees `newdecl`. Small omissions can corrupt modules, constraints, contracts, reflection parameter metadata, function multiversioning, or codegen linkage.
- Label/goto handling is sensitive to scope movement. Deferred forward gotos, computed gotos, OpenMP structured block exits/entries, exception cleanup, constexpr/consteval-if scopes, and `flag_auto_var_init` retargeting all share `named_label_entry` state. Incorrect `names_in_scope` or binding-level updates can produce missed diagnostics or wrong artificial initialization code.
- `maybe_add_deferred_init_calls` edits statement lists around labels/case labels and reuses prior `IF_STMT_VACUOUS_INIT_P` wrappers. Its assumptions about statement ordering and `.DEFERRED_INIT` call order are guarded mostly by checking asserts.
- Switch state is manually allocated/freed and not GC-managed. It assumes no garbage collection during function body processing and balanced `push_switch`/`pop_switch`.
- Builtin redeclaration compatibility has many special cases for hidden anticipated builtins, extern "C", `FILE`/`tm` placeholder types, fortified `__*_chk` names, and nothrow propagation. These cases are easy to regress when changing declaration matching.
- C++ dialect gates are widespread: C++17 noexcept types, C++17 aggregate bases, C++20 aggregate paren/designated initialization, C++23 constexpr static/thread_local locals, C++26 name-independent `_`, reflection metadata, contracts, and modules all alter behavior.
- Array sizing and initializer reshaping must avoid forcing dependent computations too early. Several paths return early on dependent indices/values to defer checks to instantiation.
- `layout_var_decl` deliberately avoids completing extern object types, because that can instantiate templates prematurely.

## Unresolved Cross-Chunk References

- `reshape_init_class` is incomplete at line 7952; the rest of class aggregate reshaping, including continuation after direct-designated member setup, is in the next chunk.
- `reshape_init_r` is forward-declared here and called by array/vector/class helpers but defined after this line range.
- `check_initializer`, `cp_finish_decl`, `store_parm_decls`, `initialize_local_var`, `expand_static_init`, `grokvardecl`, `require_complete_types_for_parms`, `check_static_variable_definition`, `make_rtl_for_nonlocal_decl`, `copy_type_enum`, `check_function_type`, `begin_destructor_body`, `record_key_method_defined`, `create_array_type_for_decl`, `get_atexit_node`, `get_dso_handle_node`, `start_cleanup_fn`, `end_cleanup_fn`, `check_special_function_return_type`, `smallest_type_location`, and other prototypes near the top are implemented later in `decl.cc`.
- `start_decl` sets up declarations but final initializer validation, dynamic/static initialization emission, RTL generation, and many variable finishing behaviors are handled by later functions outside this chunk.
- `check_tag_decl` calls `smallest_type_location`, whose implementation is outside this chunk.
- `shadow_tag` calls `finish_anon_union`, and anonymous aggregate declaration completion continues through helpers outside this chunk.
- The report does not cover the final per-file behavior of `decl.cc`; this is only the requested line range.


### chunk_915fd439163f_0002 lines 7953-16159

# Chunk Research: chunk_915fd439163f_0002

Source path: `sources/gcc/gcc/cp/decl.cc`  
Line range: 7953-16159

## Scope Notes

This chunk begins inside the aggregate initializer reshaping machinery, after earlier helpers and part of `reshape_init_class` have already been defined in a previous chunk. It ends inside `grokdeclarator`, immediately after the visible typedef/alias branch begins to transition into the next declaration category. The code in this range is a central C++ front-end declaration pipeline: it reshapes initializers, validates variable/function/type declarations, finalizes structured bindings, registers static destruction, builds pointer/member/array types, and parses most of the semantic shape of a declarator.

## APIs and Entry Points

- `reshape_init_r`, `reshape_init`, and `check_array_initializer` normalize brace-enclosed initializer lists into the shape required by aggregate, array, vector, complex, scalar, string-literal, designated-initializer, and parenthesized aggregate initialization rules.
- `check_initializer` is the main initializer verifier for a `DECL`; it completes types, reshapes constructors, invokes reference/class/aggregate initialization, stores constant initializers, creates dynamic initialization expressions, and returns code that must be emitted.
- `make_rtl_for_nonlocal_decl`, `initialize_local_var`, and `initialize_artificial_var` connect initialized declarations to statement emission, cleanup generation, visibility/commonization, layout, varpool/symtab state, and backend RTL declaration compilation.
- `omp_declare_variant_finalize_one` and `omp_declare_variant_finalize` resolve OpenMP `declare variant` attributes once a function declaration exists, adjusting `this`, SIMD clauses, ADL/qualified lookup, appended interop arguments, and attribute retention/removal.
- `cp_finish_decl` is the main declaration completion API for non-parameter declarations. It handles `auto` deduction, constexpr/constinit validation, deleted/defaulted functions, template-time initializer preservation, TYPE_DECL finalization, variable layout/initialization, structured binding finalization, OpenMP declare-target propagation, local alignment lowering, and finish-declaration plugin callbacks.
- Structured binding helpers include `find_decomp_class_base`, `get_tuple_size`, `get_tuple_element_type`, `get_tuple_decomp_init`, `lookup_decomp_type`, `cp_maybe_mangle_decomp`, `set_sb_pack_name`, `cp_decomp_size`, and `cp_finish_decomp`.
- Static destruction and initialization APIs include `declare_global_var`, `get_atexit_fn_ptr_type`, `get_cxa_atexit_fn_ptr_type`, `get_atexit_node`, `get_thread_atexit_node`, `get_dso_handle_node`, `start_cleanup_fn`, `end_cleanup_fn`, `register_dtor_fn`, and `expand_static_init`.
- Type/declarator helper APIs include `cp_complete_array_type`, `cp_complete_array_type_or_error`, `member_function_or_else`, `bad_specifiers`, `check_class_member_definition_namespace`, `build_this_parm`, `check_static_quals`, `declare_simd_adjust_this`, `grokfndecl`, `set_virt_specifiers`, `set_linkage_for_static_data_member`, `grokvardecl`, `build_ptrmemfunc_type`, `build_ptrmem_type`, `check_static_variable_definition`, `fold_sizeof_expr`, `compute_array_index_type_loc`, `compute_array_index_type`, `get_scope_of_declarator`, `create_array_type_for_decl`, location helpers, special-function return checking, `check_var_type`, `mark_inline_variable`, `name_unnamed_type`, `check_decltype_auto`, and `complain_about_incompatible_declspecs`.
- `grokdeclarator` starts at line 13981 and continues beyond this chunk. The visible part extracts decl-specifier state, declarator identity/scope, special-function kind, storage class, cv/ref/function qualifiers, attributes, parameter packs, array/function/pointer/member-pointer nesting, structured binding legality, and typedef/alias declaration construction.

## Control Flow

Initializer reshaping flows from `reshape_init` into `reshape_init_r`, which consumes a `reshape_iter` over constructor elements. The dispatcher handles complex-type initialization first, then non-aggregate/special dependent array cases, then C++11 single-element aggregate copy-like initialization, then brace elision and string-literal array initialization. It finally dispatches aggregate work to class, array, or vector-specific reshapers. The top-level `reshape_init` verifies all input elements were consumed and propagates direct/designated-initialization markers to the reshaped constructor.

`check_initializer` first completes the declared type and rejects incomplete or invalid array element types. It then handles scalar brace constraints, `CONST_DECL`, extern declarations, OpenMP mapper special cases, reference initialization, default construction checks, brace reshaping, aggregate paren initialization, compound-expression list conversion, array-size deduction, class/aggregate construction through `build_aggr_init`, and `store_init_value`. It returns side-effecting dynamic initialization code only when code emission is needed; otherwise initialization is recorded in `DECL_INITIAL` and flags.

`cp_finish_decl` acts as a multi-stage state machine. It normalizes `asm` names and in-class initialization status, performs placeholder/`auto` deduction, verifies constexpr/constinit/literal rules, diagnoses and records deleted/defaulted functions, handles template declarations by saving or partially evaluating initializers, finalizes TYPE_DECLs early, determines visibility/commonization, calls `check_initializer`, emits local DECL_EXPRs, lays out variables, emits or defers RTL, handles function defaulting, initializes automatic variables or expands static initialization, pushes delayed cleanups, completes structured bindings, rewrites OpenMP declare-target implicit attributes, lowers local alignment, and invokes `PLUGIN_FINISH_DECL`.

Structured binding finalization in `cp_finish_decomp` branches by the completed underlying type. Arrays, complex numbers, and vectors set `DECL_VALUE_EXPR` proxies to element references. Tuple-like types use `std::tuple_size`, `std::tuple_element`, and either member `get<I>` or ADL `get<I>`; tuple-like names can become real variables initialized through recursive `cp_finish_decl` calls. Class decomposition finds the one permitted base/class containing non-static data members, checks accessibility and anonymous aggregate restrictions, and builds member access value expressions. Pack bindings create a `TREE_VEC` containing the base, first pack index, and synthesized per-pack declarations.

Static initialization goes through `expand_static_init`. Function-scope statics build guard-variable control flow and, when thread-safe statics are enabled, emit calls to `__cxa_guard_acquire`, `__cxa_guard_release`, and `__cxa_guard_abort` with cleanup protection. Non-function-scope static and TLS dynamic initializers are appended to `static_aggregates` or `tls_aggregates`. Destruction registration uses `register_dtor_fn`, which either passes a class destructor directly to `__cxa_atexit`/`__cxa_thread_atexit`/AEABI variants or emits an internal cleanup function and registers that wrapper.

`grokfndecl` builds and validates a `FUNCTION_DECL`: it constructs function type variants with ref-qualifiers and exception specs, creates an implicit `this` parameter for method types, applies constraints/contracts/attributes, sets constructor/destructor/deduction-guide state, handles friend template-id rules, chooses namespace/class context, enforces `main` restrictions, checks UDL/operator properties, processes OpenMP SIMD attributes, merges out-of-class member declarations with prior class declarations, and marks virtual/inline/constexpr/consteval state.

`grokvardecl` builds `VAR_DECL`s with the right `DECL_LANG_SPECIFIC` choice, context, storage duration, linkage, TLS state, module origin, no-linkage tracking, `main` name restrictions, concept rejection, and variable-template specialization handling.

The visible part of `grokdeclarator` performs front-to-back semantic parsing of a declaration. It converts contexts such as `FUNCDEF`, `MEMFUNCDEF`, `BITFIELD`, `TPARM`, and `TEMPLATE_TYPE_ARG`; finds the innermost identifier/decomposition/name; rejects malformed special names; computes default `int` behavior and integer modifiers; checks storage-class and specifier conflicts; handles structured binding syntax constraints; applies attributes while walking array/function/pointer/reference/member-pointer declarator nodes; builds array bounds and function types; validates explicit-object member functions; builds pointer/reference/member-pointer types; handles parameter packs and VLA restrictions; validates `explicit`/`mutable`; and returns a `TYPE_DECL` for typedef/alias declarations.

## State and Data Mutations

- Declaration flags are heavily mutated: `DECL_INITIAL`, `DECL_INITIALIZED_P`, `DECL_EXTERNAL`, `DECL_NOT_REALLY_EXTERN`, `TREE_PUBLIC`, `TREE_STATIC`, `TREE_READONLY`, `TREE_CONSTANT`, `DECL_NONTRIVIALLY_INITIALIZED_P`, `DECL_DECLARED_CONSTEXPR_P`, `DECL_DECLARED_CONSTINIT_P`, `DECL_DELETED_FN`, `DECL_DEFAULTED_FN`, `DECL_INLINE_VAR_P`, `DECL_ATTRIBUTES`, `DECL_CONTEXT`, `DECL_ARGUMENTS`, `DECL_ASSEMBLER_NAME`, `DECL_HAS_VALUE_EXPR_P`, and structured-binding-specific bits.
- Type flags are updated for completed arrays and pointer-to-member-function canonical records, including `TYPE_NEEDS_CONSTRUCTING`, `TYPE_HAS_NONTRIVIAL_DESTRUCTOR`, `TYPE_PTRMEMFUNC_TYPE`, `TYPE_CANONICAL`, `TYPE_DEPENDENT_P`, and `TYPE_NAME`.
- Global/static front-end state touched in this chunk includes `static_aggregates`, `tls_aggregates`, `atexit_node`, `thread_atexit_node`, `dso_handle_node`, `cleanup_type`, `atexit_fn_ptr_type_node`, `decomp_type_table`, `input_location`, current namespace/class/function context, current statement tree full-expression mode, varpool/symtab state, offload state (`g->have_offload`, `offload_vars`), and warning/deprecated suppression state.
- `cp_finish_decomp` stores tuple decomposition declared types in `decomp_type_table` before reference collapsing, so later `decltype` behavior can recover the standard-specified type rather than the implementation variable type.
- OpenMP declare-variant processing may rewrite attribute lists in place, substitute `this` parameters in attribute trees, temporarily edit `TYPE_ARG_TYPES` on a variant to compare signatures with appended interop arguments, and prepend `"omp declare variant variant args"` attributes to variants.
- `name_unnamed_type` replaces anonymous type names across type variants or, under reflection, changes the original anonymous `TYPE_DECL` name instead. It also resets type linkage and may diagnose non-C-compatible typedef-for-linkage cases.

## Dependencies and Integration Points

- Initializer logic depends on C++ tree constructors, `CONSTRUCTOR_ELTS`, `BRACE_ENCLOSED_INITIALIZER_P`, aggregate classification, conversion machinery (`can_convert_arg`, `perform_implicit_conversion`, `store_init_value`, `build_aggr_init`), narrowing checks, and dialect flags.
- Declaration completion depends on parser/build state (`current_class_type`, `current_function_decl`, `current_namespace`, `current_binding_level`, `processing_template_decl`), template machinery (`instantiate_decl`, `do_auto_deduction`, constraints, explicit specialization checks), modules, OpenMP, reflection annotations, contracts, and plugin callbacks.
- Structured bindings depend on class layout/access (`TYPE_FIELDS`, `TYPE_BINFO`, `lookup_base`, `accessible_p`), standard library lookup for `std::tuple_size`/`std::tuple_element`, ADL/member lookup for `get`, vector subscript conversion, and recursive declaration finishing for tuple element variables.
- Static initialization/destruction depends on ABI target hooks (`targetm.cxx.*`), runtime symbols (`atexit`, `__cxa_atexit`, `__cxa_thread_atexit`, `__aeabi_atexit`, guard functions, `__dso_handle`), language context switching, and statement generation helpers.
- Array and VLA handling depends on constant-expression folding, type-dependent/value-dependent expression checks, sanitizer instrumentation (`ubsan_instrument_vla`), `variable_size`, and statement emission for VLA bounds.
- `grokdeclarator` depends on parser-produced `cp_declarator` chains and `cp_decl_specifier_seq`, identifier/operator encodings, namespace/class scope resolution, parameter grokking, late return type splicing, attribute handling, and special-function classification from earlier parsing.

## Risks and Edge Cases

- `cp_finish_decl` is a high-risk integration point because it combines type deduction, initializer digestion, statement emission, symbol-table setup, static initialization, structured bindings, OpenMP, modules, reflection, and plugins. Small ordering changes can affect diagnostics, code generation, template instantiation, or ABI names.
- Structured binding pack handling creates copied declarations, synthetic names, `TREE_VEC` value expressions, and recursive `cp_finish_decl` calls. This is sensitive to declaration order, pack index math, namespace-scope debug hooks, and whether a binding is a proxy or a real variable.
- Tuple-like decomposition temporarily changes `input_location` around `get<I>` lookup and `tuple_element` queries, then restores it. Error paths must preserve useful diagnostics and avoid stale location state.
- OpenMP declare-variant finalization mutates existing function type argument chains for structural comparison and restores them afterward. This is fragile if early returns or future edits bypass restoration.
- Static local initialization guard generation has exception-safety and thread-safety requirements; the guard release, abort cleanup, destructor registration, and initializer emission order are semantically constrained.
- `register_dtor_fn` must match target ABI calling conventions and argument order for `__cxa_atexit`, `__cxa_thread_atexit`, and AEABI. It also handles constexpr destruction specially, so incorrect constant-destruction classification can suppress or duplicate destructor registration.
- Array-bound handling mixes standard diagnostics, GNU VLA extensions, SFINAE behavior via `complain`, sanitizer side effects, and template-dependent index types. Folding or diagnostic changes here can alter substitution success and runtime instrumentation.
- `grokdeclarator` carries many bit-packed meanings through integers such as `inlinep`, `staticp`, `explicitp`, and special-function flags. The visible code often clears or repurposes these after diagnostics; downstream chunks depend on those normalized values.
- Reflection and annotation support adds nontraditional attribute/annotation ordering requirements, especially around function parameter annotations and declarator-id attributes.

## Unresolved Cross-Chunk References

- The chunk begins after the start of aggregate reshaping logic. Helpers and state used by `reshape_init_r`, including `reshape_iter`, `consume_init`, `reshape_init_class`, `reshape_init_array`, `reshape_init_vector`, raw-data handling, and the earlier part of the class aggregate loop, are defined before line 7953.
- `cp_finish_decl` relies on earlier declarations and helpers not fully visible here, including `grok_reference_init`, `maybe_deduce_size_from_array_init`, `layout_var_decl`, `record_unknown_type`, label/goto safety machinery, and numerous declaration/linkage utilities.
- `grokdeclarator` is incomplete in this chunk. After line 16159 it still needs to handle non-typedef variable/function/field/parameter cases and return the final `DECL` or `TYPE`; downstream behavior for fields, bitfields, parameters, functions, and initialized variables is in the next chunk.
- `grokfndecl` and `grokvardecl` call downstream merge/lookup/module/template routines such as `duplicate_decls`, `check_classfn`, `check_explicit_specialization`, `grokclassfn`, `pushdecl`, and module redeclaration checks whose implementations are outside this slice.
- Static initialization queues `static_aggregates` and `tls_aggregates` are appended here, but their final emission is outside the chunk.
- Contract-specifier support is only attached/rebuilt here; parsing and final semantic enforcement are external.
- OpenMP declare-target and declare-variant state is adjusted here, but later offload emission and mapper handling are outside this range.


### chunk_a20e618e49ba_0003 lines 16160-21385

# Chunk Research: chunk_a20e618e49ba_0003

Source: `sources/gcc/gcc/cp/decl.cc`
Line range: 16160-21385

## Scope

This chunk begins in the final third of `grokdeclarator` and runs through the end of `decl.cc` before `gt-cp-decl.h` inclusion. It covers declaration construction for parameters, fields, functions, variables, friends, and static members; parameter/default-argument validation; special member and operator classification; tag lookup and base-class graph setup; enum creation/completion; function-definition setup/body/finalization; incomplete variable tracking; cleanup construction; static-member-function type conversion; COMDAT grouping; auto return deduction checks; and explicit-specifier normalization.

## APIs and Entry Points

- `require_complete_types_for_parms(tree parms)`: completes and relayouts parameter types for function definitions, updates `DECL_ARG_TYPE`, warns about ABI changes, and marks bad parameters as `error_mark_node`.
- `local_variable_p(const_tree t)` and `local_variable_p_walkfn(...)`: identify local variables, parameters, and `this` references for default-argument validation, skipping unevaluated contexts and type subtrees.
- `check_default_argument(tree decl, tree arg, tsubst_flags_t complain)`: validates default arguments, performs unevaluated implicit conversion to the parameter type, rewrites harmless null pointer constants to `nullptr_node`, and rejects local variable or `this` use.
- `type_is_deprecated(tree type)` / `type_is_unavailable(tree type)`: recursively inspect types, type names, pointer/reference/function/array/member-function-pointer wrappers, and overloaded variants for deprecated/unavailable markers.
- `grokparms(tree parmlist, tree *parms)`: converts parsed parameter declarations into a function parameter type list, emits diagnostics for invalid `void`, deprecated/unavailable/volatile parameter types, top-level cv stripping, invalid method-type parameters, unknown-bound arrays before C++17, and non-template default arguments.
- `copy_fn_p`, `move_fn_p`, `move_signature_fn_p`: classify copy and move constructors/assignment operators, including explicit-object member functions, optional trailing parameters, template/member-template exclusions, and pass-by-value invalid copy constructor detection.
- `grok_special_member_properties(tree decl)` and `grok_ctor_properties(...)`: update class flags for user/default/copy/list/constexpr constructors, copy assignment, and conversion operators; reject invalid copy-constructor shape `X(X)`.
- `grok_op_properties(tree decl, bool complain)`: validates overloaded operator declarations, records overloaded-operator code, handles allocation/deallocation operators, enforces member/non-member/static constraints, argument arity, no ellipsis/default arguments, conversion warnings, and Effective C++ warnings.
- `tag_name(enum tag_types code)`, `check_elaborated_type_specifier(...)`, `lookup_and_check_tag(...)`, `xref_tag(...)`: implement elaborated-type lookup, diagnostics, template handling, module redeclaration checks, and creation of forward class/union tags.
- `xref_basetypes(tree ref, tree base_list)`: builds direct/virtual base `binfo` hierarchy, checks base completeness and validity, applies base annotations, handles aggregate/POD flags, tracks diamond/repeated bases, and propagates inherited class flags.
- Enum APIs: `copy_type_enum`, `start_enum`, `enum_with_enumerator_for_linkage_p`, `finish_enum_value_list`, `finish_enum`, `build_enumerator`, `lookup_enumerator`, `cxx_simulate_enum_decl`.
- Simulated declarations: `cxx_simulate_record_decl` builds a synthetic record type from supplied fields.
- Function-definition APIs: `check_function_type`, `implicit_default_ctor_p`, `build_clobber_this`, `start_preparsed_function`, `start_function`, `use_eh_spec_block`, `do_push_parm_decls`, `store_parm_decls`, `maybe_prepare_return_this`, `maybe_return_this`, `begin_destructor_body`, `begin_function_body`, `finish_function_body`, `outer_curly_brace_block`, `finish_function`.
- Method and variable helpers: `grokmethod`, `maybe_register_incomplete_var`, `complete_vars`, `cxx_maybe_build_cleanup`.
- Type/linkage utilities: `static_fn_type`, `revert_static_member_fn`, `cp_tree_node_structure`, `cp_missing_noreturn_ok_p`, `cxx_comdat_group`, `fndecl_declared_return_type`, `undeduced_auto_decl`, `require_deduced_type`, `build_explicit_specifier`.

## Control Flow

The chunk starts inside `grokdeclarator`. It finalizes typedef-derived array/function handling, handles `TYPENAME` contexts, rejects abstract declarations in non-type contexts, validates `requires` placement, converts array/function parameter types to pointer types, turns eligible class-scope function types into member-function types, and constructs the final declaration according to context:

- `PARM`: builds `PARM_DECL`, records array-parameter decay, rejects bad specifiers and invalid placeholder parameters.
- `FIELD`: handles non-static data members, static data members, friend functions/classes, member functions, flexible array members, incomplete member types, invalid `concept`/`constexpr`/`constinit`/`consteval`, thread-local static members, class-scope constraints, and annotations on non-defining friends.
- Function declarations outside `FIELD`: validates storage/thread/constinit/virt-specifier misuse, rejects constructors/destructors in non-class scope, calls `grokfndecl`, handles explicit specifiers and invalid static linkage.
- Variables: calls `grokvardecl`, applies member context, constexpr/external restrictions, inline variable marking, decomposition declaration metadata, storage-class flags, variable constexpr/constinit flags, function result declaration setup, and `cp_apply_type_quals_to_decl`.

After `grokdeclarator`, the flow shifts to independent helpers:

1. Parameter lists are normalized by `grokparms`, with `check_default_argument` invoked for non-template default arguments.
2. Special members and operators are classified before class method checks and overload resolution use their flags.
3. Tag lookup and `xref_tag` provide forward references or existing type validation for class/union/enum names, including module-specific redeclaration handling.
4. `xref_basetypes` constructs inheritance metadata immediately after class tag creation and before class layout.
5. Enum processing is split into `start_enum`, repeated `build_enumerator` calls, `finish_enum_value_list`, and `finish_enum`.
6. Function definitions enter through `start_function` or `start_preparsed_function`, which set current function/class/template state, validate types, create result declarations, bind parameters, set linkage/interface/visibility, set up statement lists and contracts, and start lambda/function scopes.
7. Function bodies use `begin_function_body` / `finish_function_body` to bracket the actual compound statement and constructor/destructor prologue/epilogue semantics.
8. `finish_function` closes the statement tree, handles coroutines/contracts/EH specs, auto return deduction, missing return diagnostics, lambda constexpr marking, plugin callbacks, folding/genericization, NRV, unused warnings, no-throw inference, cleanup of current function state, and coroutine/contract outline emission.

## State and Data Mutations

- Declaration flags are heavily mutated: `DECL_EXTERNAL`, `DECL_THIS_EXTERN`, `DECL_THIS_STATIC`, `DECL_REGISTER`, `DECL_DECLARED_CONSTEXPR_P`, `DECL_DECLARED_CONSTINIT_P`, `DECL_STATIC_FUNCTION_P`, `DECL_NONCONVERTING_P`, `DECL_IN_AGGR_P`, `DECL_MODULE_EXPORT_P`, `DECL_RESULT`, `DECL_ARGUMENTS`, `DECL_INITIAL`, `DECL_SAVED_TREE`, `DECL_CONTEXT`, `TREE_PUBLIC`, `TREE_STATIC`, and operator new/delete markers.
- Class/type flags are set or propagated: `TYPE_HAS_USER_CONSTRUCTOR`, `TYPE_HAS_COPY_CTOR`, `TYPE_HAS_CONST_COPY_CTOR`, `TYPE_HAS_DEFAULT_CONSTRUCTOR`, `TYPE_HAS_LIST_CTOR`, `TYPE_HAS_CONSTEXPR_CTOR`, `TYPE_HAS_COPY_ASSIGN`, `TYPE_HAS_CONST_COPY_ASSIGN`, `TYPE_HAS_CONVERSION`, `TYPE_HAS_NEW_OPERATOR`, `TYPE_HAS_ARRAY_NEW_OPERATOR`, `TYPE_GETS_DELETE`, `CLASSTYPE_NON_AGGREGATE`, `CLASSTYPE_NON_LAYOUT_POD_P`, `CLASSTYPE_DIAMOND_SHAPED_P`, `CLASSTYPE_REPEATED_BASE_P`, `CLASSTYPE_VBASECLASSES`, `TYPE_BINFO`, `TYPE_VALUES`, enum min/max/precision/alignment/mode fields, `ENUM_UNDERLYING_TYPE`, `SCOPED_ENUM_P`, and opaque/fixed-underlying enum flags.
- Global/current parser state is changed: `current_function_decl`, `current_class_type`, `current_class_ptr`, `current_in_charge_parm`, `current_vtt_parm`, `current_binding_level`, `function_depth`, `cp_function_chain`, `current_eh_spec_block`, `input_location` in simulation, and vectors such as `incomplete_vars` and `keyed_classes`.
- Template and module state is consulted and sometimes adjusted through `processing_template_decl`, `push_template_decl`, `maybe_begin_member_template_processing`, `set_instantiating_module`, `set_originating_module`, `module_may_redeclare`, and module export/import flags.
- Cleanup generation may mark variables as used, attach scope cleanups, set `cp_function_chain->throwing_cleanup`, and clear expression locations on destructor/cleanup calls for debugger behavior.

## Dependencies

This chunk depends on earlier declaration parsing and semantic helpers, especially `grokdeclarator` setup variables and earlier definitions of `grokfndecl`, `grokvardecl`, `bad_specifiers`, `check_var_type`, `cp_build_parm_decl`, `build_memfn_type`, `apply_memfn_quals`, `set_virt_specifiers`, `store_explicit_specifier`, `check_explicit_specialization`, `mark_inline_variable`, `set_linkage_for_static_data_member`, and friend handling via `do_friend` / `make_friend_class`.

Class/type logic depends on class and name-lookup infrastructure: `lookup_name`, `lookup_elaborated_type`, `pushtag`, `make_class_type`, `redeclare_class_template`, `current_template_constraints`, `begin_class_definition`, `finish_struct`, `finish_member_declaration`, `copy_binfo`, `fixup_type_variants`, `complete_type_or_else`, `dependent_type_p`, and many `CLASSTYPE_*`/`TYPE_*` accessors.

Enum logic depends on constant evaluation and conversion helpers: `maybe_fold_non_dependent_expr`, `build_expr_type_conversion`, `perform_implicit_conversion`, `cxx_constant_value`, `int_fits_type_p`, `fold_convert`, `set_min_and_max_values_for_integral_type`, `rest_of_type_compilation`, and `clear_cv_and_fold_caches`.

Function lifecycle code depends on binding, template, RTL/function, statement, diagnostics, contracts, coroutine, OpenMP, Objective-C++, lambda, sanitizer, visibility, and genericization subsystems: `allocate_struct_function`, `begin_scope`, `store_parm_decls`, `start_function_contracts`, `maybe_apply_function_contracts`, `cp_coroutine_transform`, `cp_ubsan_maybe_initialize_vtbl_ptrs`, `initialize_vtbl_ptrs`, `push_base_cleanups`, `finish_eh_spec_block`, `cp_fold_function`, `cp_genericize`, `expand_or_defer_fn`, and plugin callbacks.

## Risks and Edge Cases

- The chunk starts mid-`grokdeclarator`; correct interpretation of local variables such as `decl_context`, `ctype`, `staticp`, `friendp`, `sfk`, `initialized`, `flags`, `declspecs`, `reqs`, and `type_quals` requires the previous chunk.
- Error recovery intentionally returns `error_mark_node`, null declarations, or dummy enum/class types in many branches. Downstream code must tolerate partially initialized declarations and types.
- Friend declarations have special handling for ignored standard attributes, annotations, module origin, defaulted in-class functions, and non-defining friend declarations. Mis-ordering attribute consumption would change warnings or attach attributes to the wrong entity.
- `grokparms` strips top-level qualifiers from function parameter types but preserves declaration types where needed. Consumers must distinguish function type list entries from `PARM_DECL` types.
- Explicit-object member functions alter copy/move detection because the object parameter is inspected before user parameters. This affects special member recognition and diagnostics.
- `grok_op_properties` has dialect-sensitive behavior for C++23 static `operator()`/`operator[]` and multidimensional `operator[]`; arity logic is intentionally different for member vs non-member operators.
- `xref_basetypes` uses `TYPE_MARKED_P` temporarily for duplicate/recursive-base detection and later for repeated-base detection. Early returns or new error paths must unmark types correctly.
- Enum completion intentionally separates the enum type's machine representation from diagnostic-only narrowed `ENUM_UNDERLYING_TYPE` precision. Changing this risks middle-end range assumptions.
- `finish_function` contains several ordering-sensitive steps: coroutine transform before EH/contracts finalization, statement-list pop before binding-level cleanup, constexpr body save before NRV, folding before genericization, and state reset before outlined coroutine/contract emission.
- `cxx_maybe_build_cleanup` combines GNU `cleanup` attributes with C++ destructor calls and constant-destruction handling. It also marks declarations used and records throwing cleanups, so it has semantic side effects beyond returning an expression.
- `revert_static_member_fn` removes the implicit object parameter and clears member-function qualifiers; callers must only use it after a member function is known to be static.

## Unresolved Cross-Chunk References

- The first lines are a continuation of `grokdeclarator`; the beginning of that function, its local variable initialization, and earlier declarator classification are outside this chunk.
- Many callees are defined earlier or in other files: `grokfndecl`, `grokvardecl`, `cp_finish_decl`, `finish_struct`, `pushdecl`, `duplicate_decls`, template substitution/deduction helpers, module ownership helpers, and contract/coroutine implementations.
- The parser call sites that decide when to invoke `start_enum`, `build_enumerator`, `finish_enum_value_list`, `start_function`, `begin_function_body`, `finish_function_body`, `finish_function`, and `grokmethod` are outside this chunk.
- ABI-sensitive behavior depends on target hooks (`targetm.cxx.cdtor_returns_this`, `targetm.warn_func_return`), target thunk/COMDAT macros, and command-line flags such as `flag_lifetime_dse`, `flag_coroutines`, `flag_strict_enums`, `flag_short_enums`, `flag_modules`, and sanitizer flags.
- The generated GC metadata include `gt-cp-decl.h` appears after the chunk and is not covered here.

