# Chunk Research: chunk_caf7ba3ac3ab_0005

Source path: `sources/gcc/gcc/cp/pt.cc`
Line range: 33166-33932

## Scope

This chunk covers the final 767 lines of `pt.cc`. It starts inside `convert_generic_types_to_packs` after that function has already selected the innermost `current_template_parms`, and it runs through the end of the file, including `#include "gt-cp-pt.h"`.

The visible code is a set of late template-processing utilities:

- generic type parameter to parameter-pack rewriting for expansion statements or generic functions;
- registration and iteration helpers for declaration/type specialization hash tables;
- lowering of C++ expansion statements represented as `TEMPLATE_FOR_STMT`;
- validation/conversion support for `std::meta::reflect_constant`-style reflection constants;
- template-processing initialization/statistics;
- a small `CHECKING_P` selftest for `type_dependent_expression_p`.

## APIs And Entry Points

- `convert_generic_types_to_packs(tree parm, int start_idx, int end_idx)` is entered before the chunk begins. The visible part builds a replacement template-argument vector, rewrites selected current generic type parameters into type parameter packs, updates constraints, appends outer template arguments when nested, and returns `tsubst(parm, replacement, tf_none, NULL_TREE)`.
- `declare_integer_pack()` declares frontend builtin `__integer_pack(int)` as a constexpr const library function and marks it as `CP_BUILT_IN_INTEGER_PACK`.
- `walk_specializations(bool decls_p, void (*fn)(bool, spec_entry *, void *), void *data)` iterates either `decl_specializations` or `type_specializations` and invokes the callback for every hash entry.
- `match_mergeable_specialization(bool decl_p, spec_entry *elt)` probes the appropriate specialization hash table with `NO_INSERT` and returns the existing `spec` or `NULL_TREE`.
- `get_mergeable_specialization_flags(bool decl_p, tree tmpl, tree decl)` computes bit flags for whether a specialization is currently present in `DECL_TEMPLATE_INSTANTIATIONS` (`1`) and, for partial class specializations, `DECL_TEMPLATE_SPECIALIZATIONS` (`2`).
- `add_mergeable_specialization(bool decl_p, spec_entry *elt, tree decl, unsigned flags)` inserts an already-built specialization entry into the declaration or type specialization table, then conditionally restores instantiation and partial-specialization list membership according to `flags`.
- `finish_expansion_stmt(tree expansion_stmt, tree args, tsubst_flags_t complain, tree in_decl)` lowers a `TEMPLATE_FOR_STMT` expansion statement by determining its expansion kind, creating per-element declarations, substituting the body for each element, and rewriting exposed `break`/`continue` statements into labels and gotos.
- `convert_reflect_constant_arg(tree type, tree expr)` validates a reflection constant argument as a non-type template-parameter argument by calling `invalid_nontype_parm_type_p` and `convert_nontype_argument`.
- `init_template_processing()` creates the declaration/type specialization hash tables and declares `__integer_pack` for C++11 and later.
- `print_template_statistics()` prints specialization table size, element count, and collision statistics to `stderr`.
- Under `#if CHECKING_P`, `selftest::cp_pt_cc_tests()` runs `test_type_dependent_expression_p()`.

## Control Flow

`convert_generic_types_to_packs` visible flow:

- Allocates `replacement` with one slot per innermost template parameter.
- Copies arguments before `start_idx` unchanged from current parameter types.
- For each parameter in `[start_idx, end_idx)`, copies the original type, reduces its template parameter level, rewires type-decl/name/main-variant/canonical fields, marks it as `TEMPLATE_TYPE_PARAMETER_PACK`, and stores it in `replacement`.
- Mutates the existing template parameter node so `TREE_VALUE(node)` points at `TREE_CHAIN(t)`, replacing the old current parameter representation with the new pack form.
- If the old node has a concept constraint, asserts it is a concept check, replaces the first argument with the new pack type, wraps the constraint in a left unary `&&` fold with `UNKNOWN_LOCATION`, stores the fold back on the parameter, finds the same constraint in `TEMPLATE_PARMS_CONSTRAINTS(current_template_parms)`, and replaces that occurrence.
- Copies arguments after `end_idx`, prepends outer template arguments for nested template depths, and substitutes the target parameter.

Specialization helpers have direct table/list flow:

- `walk_specializations` performs a simple hash-table iteration with no filtering.
- `match_mergeable_specialization` is a read-only lookup.
- `get_mergeable_specialization_flags` scans `DECL_TEMPLATE_INSTANTIATIONS(tmpl)` for either `decl` or `TREE_TYPE(decl)` depending on `decl_p`; then, only when `TREE_TYPE(decl)` is a partial class-template specialization, scans `DECL_TEMPLATE_SPECIALIZATIONS(tmpl)`.
- `add_mergeable_specialization` inserts into the matching hash table. Duplicate declaration entries are checking-asserted impossible. Duplicate type entries are only accepted for constrained partial type specializations, where the new type's `TYPE_CANONICAL` is copied from the existing entry.

Expansion-statement lowering flow:

- `finish_expansion_stmt` reads `TEMPLATE_FOR_EXPR` and `TEMPLATE_FOR_DECL`, bailing out on prior errors. Decomposition declarations are encoded as a `TREE_VEC` whose element 0 is the range declaration and remaining elements are decomposition bindings.
- The function classifies the expansion as `esk_enumerating` for brace-enclosed initializers, `esk_iterating` for non-array range-like expressions accepted by range-for lookup, or `esk_destructuring` otherwise.
- For iterating expansions, it delegates range setup to `cp_build_range_for_decls`, then computes a constant expansion count by simulating `begin != end`, `++begin`, and a `ptrdiff_t` counter inside an immediate-context override. The count is accepted only if `cxx_constant_value` yields an unsigned host-wide integer.
- For destructuring expansions, it obtains the decomposition size with `cp_decomp_size`, creates an artificial `auto&&` holder initialized from the expansion expression, builds artificial decomposition declarations, and records whether the original expression was an lvalue for later rvalue casting.
- For each element index `i < n`, it opens a block, temporarily changes an enclosing `sk_template_for` binding level to `sk_block` to avoid redeclaration diagnostics during lowered-body replay, clones/substitutes the range declaration type and attributes, and computes the per-element initializer according to the expansion kind.
- Enumerating uses `CONSTRUCTOR_ELT(expansion_init, i)->value`.
- Iterating constructs an offset `i` converted to the `decltype(begin - begin)` type, builds `begin + offset`, deduces an artificial `__for_iter` type, declares/initializes `__for_iter`, and initializes the user declaration from `*__for_iter`.
- Destructuring initializes from the prebuilt decomposition declaration; for non-lvalue originals it casts through an rvalue reference to preserve move-like behavior.
- If the user declaration itself is a decomposition, new binding declarations are created for each binding name. Pack bindings receive a `TYPE_PACK_EXPANSION` whose pattern is a `DECLTYPE_TYPE` referring to the new binding declaration.
- The body is instantiated by registering local specializations from newly-created declarations back to the original parsed declarations, then calling `tsubst_stmt(TEMPLATE_FOR_BODY(...), targs, complain, ...)`. Outside template substitution (`args == NULL_TREE`), the function pushes a synthetic template-instantiation level with `targs = { i + 1 }` for diagnostics.
- After each lowered body, `expansion_stmt_find_bc_r` rewrites top-level `break` and `continue` relative to the expansion statement. Per-iteration `continue` labels are emitted immediately after that iteration body; a shared `break` label is emitted after the whole expansion.
- When lowering outside templates (`args == NULL_TREE`), the original range declaration and decomposition declarations are poisoned by setting `TREE_TYPE` to `error_mark_node` and clearing value expressions.

`expansion_stmt_find_bc_r` is a tree-walk callback that stops at nested loops, nested expansion statements, and types. It traverses non-body operands of nested loop/switch constructs but avoids rewriting `break` inside switches. Eligible `BREAK_STMT` and `CONTINUE_STMT` nodes are replaced with `GOTO_EXPR` nodes to lazily-created artificial labels marked with `LABEL_DECL_BREAK` or `LABEL_DECL_CONTINUE`.

The final initialization/statistics/selftest functions are straightforward: initialization allocates global hash tables; statistics prints current table counters; the selftest toggles `processing_template_decl` and asserts dependency behavior for unresolved identifiers, null/error operands, and location-wrapped `USING_DECL`.

## State And Invariants

- `decl_specializations` and `type_specializations` are global GC-managed hash tables created by `init_template_processing`. The general template is explicitly not stored in these tables.
- `spec_entry` hashing/equality and the `spec_entry` layout are defined outside this chunk. The visible code assumes `spec_entry` contains at least `tmpl`, `args`, and `spec`.
- `add_mergeable_specialization` relies on callers passing flags from `get_mergeable_specialization_flags` before module streaming or merge operations alter list membership.
- The type-specialization path tolerates duplicate constrained partial type specializations only by canonical-type unification; other duplicates are treated as checking failures.
- `convert_generic_types_to_packs` mutates `current_template_parms`, individual parameter nodes, their constraints, and the aggregate template requirements tree. It assumes the searched constraint is present: `find_template_requirement` is dereferenced without a null check.
- Expansion lowering mutates binding levels, creates artificial declarations, registers local specializations for substitution, appends statements to the current statement list via `add_stmt`, and can overwrite original parsed declarations with `error_mark_node` after non-template lowering.
- `finish_expansion_stmt` treats `args == NULL_TREE` as immediate lowering outside an existing template substitution and `args != NULL_TREE` as lowering during `tsubst_stmt`.
- For constexpr expansion declarations, generated range/iterator declarations are made readonly and sometimes static, matching helper behavior in `cp_build_range_for_decls`.
- Break label state persists across all iterations in a single `finish_expansion_stmt` call, while continue label state is reset for each lowered iteration.
- The selftest intentionally increments `processing_template_decl` manually and must decrement it before returning.

## Dependencies

- Template tree macros and node contracts: `TEMPLATE_FOR_DECL`, `TEMPLATE_FOR_EXPR`, `TEMPLATE_FOR_BODY`, `TEMPLATE_FOR_SCOPE`, and `TEMPLATE_FOR_INIT_STMT` are declared in `cp-tree.h`; `TEMPLATE_FOR_STMT` has five operands.
- Specialization table support depends on `spec_hasher`, `spec_hash_table`, `decl_specializations`, `type_specializations`, `DECL_TEMPLATE_INSTANTIATIONS`, `DECL_TEMPLATE_SPECIALIZATIONS`, `CLASSTYPE_TEMPLATE_INFO`, `CLASSTYPE_USE_TEMPLATE`, and module helpers such as `set_defining_module_for_partial_spec`.
- Module import/export code outside this chunk calls `get_mergeable_specialization_flags`, `match_mergeable_specialization`, `add_mergeable_specialization`, and `walk_specializations` to stream and reconstruct mergeable template specializations.
- Parser code outside this chunk constructs `TEMPLATE_FOR_STMT` nodes, packages decomposition declarations into `TREE_VEC`, and calls `finish_expansion_stmt` immediately outside templates. `tsubst_stmt` also calls `finish_expansion_stmt` when substituting expansion statements.
- Range and decomposition lowering depend on parser/semantic helpers including `cp_perform_range_for_lookup`, `cp_build_range_for_decls`, `build_range_temp`, `cp_decomp_size`, `fit_decomposition_lang_decl`, `lookup_decomp_type`, `unlowered_expr_type`, `cp_finish_decl`, and `do_auto_deduction`.
- Statement rewriting depends on `cp_walk_tree`, `TREE_CODE_LENGTH`, statement operand macros for loops/switches, label creation, and `build1_loc`/`build1`.
- Reflection users in `reflect.cc` call `convert_reflect_constant_arg` for `reflect_constant`, `reflect_object`, and `reflect_function`. A visible comment in `tree.cc` says another annotation path should eventually use it but currently avoids it due to crashes.
- Frontend startup calls `init_template_processing` from language-dependent initialization; statistics call `print_template_statistics`; C++ selftest dispatch calls `cp_pt_cc_tests`.
- `declare_integer_pack` depends on builtin IDs and frontend builtin registration: `push_library_fn`, `set_decl_built_in_function`, `BUILT_IN_FRONTEND`, and `CP_BUILT_IN_INTEGER_PACK`.

## Risks

- Chunk-boundary risk: line 33166 starts after `convert_generic_types_to_packs` has already initialized `current` and `depth`; the helper `find_template_requirement` and function comment are just before this chunk.
- Constraint mutation risk: `convert_generic_types_to_packs` edits a concept-check operand in place before wrapping it in a fold. If the same constraint tree is shared unexpectedly, this can affect other template requirement views.
- Null-dereference risk: the result of `find_template_requirement` is not checked before `*reqs = fold`; this relies on the template requirements tree containing the exact constraint pointer.
- Specialization duplicate risk: declaration duplicate insertion is only protected by checking assertions. Non-checking builds rely on upstream merge logic to avoid duplicates.
- Canonical-type risk: duplicate constrained partial type specializations are collapsed by copying `TYPE_CANONICAL`, so incorrect duplicate classification can make distinct types compare as the same.
- Expansion count risk: iterating expansion statements require a compile-time-computable distance from begin to end. If the synthetic loop does not fold to an unsigned host-wide integer, `n` remains zero and no body instances are emitted.
- Diagnostic-state risk: `finish_expansion_stmt` temporarily edits `current_binding_level->level_chain->kind`. Any early exit in the per-iteration body after this edit would need to preserve restoration; the visible control path restores after `cp_finish_decl`.
- Declaration lifetime risk: after non-template lowering, original parsed range/decomposition declarations are poisoned with `error_mark_node`; later users must rely on registered local specializations or lowered declarations, not the originals.
- Break/continue rewrite risk: the walker intentionally does not descend into nested loop bodies, nested expansion bodies, or switch bodies in the same way. Misclassification would change jump targets across lowered expansion boundaries.
- Reflection diagnostic risk: `convert_reflect_constant_arg` passes `tf_none`, so it generally returns `error_mark_node` without emitting the detailed diagnostics that `tf_error` would produce; callers convert that into reflection exceptions or generic failure paths.
- Selftest state risk: `test_type_dependent_expression_p` assumes `processing_template_decl` is initially false.

## Unresolved Cross-Chunk References

- The beginning of `convert_generic_types_to_packs` and `find_template_requirement` are immediately before the chunk and are needed to understand input setup and requirement-tree search details.
- Definitions of `spec_entry`, `spec_hasher::hash`, and `spec_hasher::equal` are earlier in `pt.cc`.
- The full implementation of `convert_nontype_argument`, `invalid_nontype_parm_type_p`, `do_auto_deduction`, `tsubst_stmt`, `register_local_specialization`, `push_tinst_level_loc`, and `local_specialization_stack` is outside this chunk.
- Parser construction of expansion statements, including syntax, initialization statement handling, and decomp vector ordering, is in `parser.cc` outside this file chunk.
- Module merge semantics for specialization flags and when duplicate constrained partial specializations arise are in `module.cc`.
- The reflection library semantics that motivate `convert_reflect_constant_arg` are in `reflect.cc`; this chunk only exposes the conversion hook.
- Generated GC marking/root metadata for this file is included via `gt-cp-pt.h` at the end, but the generated file contents are outside this chunk.
