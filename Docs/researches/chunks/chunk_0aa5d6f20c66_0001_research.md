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
