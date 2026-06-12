# Chunk Research: chunk_9c7473e1d8e3_0001

Source: `sources/gcc/gcc/cp/cp-tree.h`
Line range: 1-6754

## Scope

This chunk covers the first two thirds of the GCC C++ front-end umbrella header. It defines the C++ front end's public tree node model, global tree indices, language-specific type and declaration payloads, flag accessors, parser/function scope state, template metadata structures, overload/range iterators, and common bitmask flags used by name lookup, conversions, type comparison, template substitution, diagnostics, and formatting.

Most content is declarative rather than executable: macros map shared GCC `tree` fields to C++ semantics, `GTY` structures describe garbage-collected node layouts, and `extern` declarations expose global state owned by other front-end translation units. Inline behavior is limited to small accessors, iterator operations, and RAII sentinels for parser/evaluation state.

## APIs And Entry Points

- `cp_expr` wraps a `tree` with a `location_t` and a decimal-literal bit, providing implicit `tree` conversion, range access, location mutation, and optional location wrapping.
- `cp_global_trees[CPTI_MAX]` and the `CPTI_*` enum define cached C++ global nodes: language identifiers, ABI/runtime declarations, exception specs, namespace nodes, vtable-related types, module-sensitive nodes, reflection/contract support nodes, and standard library hooks.
- Language-specific node layouts include `lang_identifier`, `template_parm_index`, `ptrmem_cst`, `tree_overload`, `tree_baselink`, deferred parse/noexcept/static assert/trait/lambda/template-info/constraint nodes, `tree_tu_local_entity`, `lang_tree_node`, `lang_type`, and `lang_decl`.
- Iterator APIs include `ovl_iterator`, `ovl_range`, `lkp_iterator`, `lkp_range`, `raw_data_iterator`, and `raw_data_range` for overload sets, nested lookup results, and `RAW_DATA_CST` bytes.
- RAII/state helpers include `releasing_vec`, `processing_template_decl_sentinel`, `warning_sentinel`, `iloc_sentinel`, `temp_override`, `in_consteval_if_p_temp_override`, `cp_unevaluated`, `cp_evaluated`, and `local_specialization_stack`.
- Major accessor macro families cover identifiers, overloads, baselinks, lambdas, constraints, modules, reflection/splicing, saved scopes, current function state, class types, vtables/binfos, declaration language-specific data, constructors/destructors/thunks/coroutines, templates, parameter packs, fold expressions, call/aggr-init/vector-init expressions, statements, `TARGET_EXPR`s, template parameters, and diagnostic formatting flags.
- Important externally owned state declared here includes `scope_chain`, `statement_code_p`, `integer_two_node`, `function_depth`, specialization comparison flags, `cp_unevaluated_operand`, `current_class_depth`, `static_decls`, `keyed_classes`, EOF/mangling flags, global/static/TLS initializer lists, and `dynamic_initializers`.

## Control Flow

The header itself does not implement a compilation pass, but it defines much of the control surface that other C++ front-end files use.

`cp_expr` construction immediately derives or applies source locations to wrapped trees. `set_location`, `set_range`, and `maybe_add_location_wrapper` mutate the stored expression and synchronize location metadata where possible.

Tree checking macros switch behavior under `ENABLE_TREE_CHECKING`: checked builds route through helpers such as `template_info_decl_check`, `decl_template_parm_check`, `THUNK_FUNCTION_CHECK`, and `LANG_DECL_*_CHECK`; unchecked builds reduce these to raw field access. Many accessor macros therefore encode debug-time invariants while staying zero-cost in release builds.

Overload iteration is a small state machine. `ovl_iterator` walks a one-dimensional overload chain and asserts against unexpected nested overloads unless allowed. `lkp_iterator` extends it by using `maybe_push` and `pop` to flatten the two-dimensional overload lists produced by name lookup.

The scope/function sentinels implement scoped state restoration. They save global or thread-current parser flags such as `processing_template_decl`, warning flags, `input_location`, arbitrary variables, `in_consteval_if_p`, and unevaluated/evaluated operand counts, then restore them in destructors. This is the primary executable control-flow pattern visible in the chunk.

Accessor control flow is mostly encoded through predicates and bit tests. For example, class tests distinguish wildcard, record, union, polymorphic, aggregate, anonymous, and template states; declaration predicates distinguish constructors, destructors, clones, thunks, explicit-object member functions, friend contexts, local aliases, inline variables, deleted/defaulted functions, template instantiations, and coroutine helper roles.

The line range ends in the tree-formatting flag section after `TFF_XOBJ_FUNC`; the `strip_typedefs` flag definitions and most function prototypes begin outside this chunk.

## State And Data

- Global cached trees are centralized in `cp_global_trees`; macros provide stable names for identifiers, namespaces, ABI types, exception specs, runtime hooks, contracts, reflection metadata, and special C++ front-end sentinels.
- C++ tree-node payloads are garbage-collector annotated with `GTY`, and `lang_tree_node` registers the union variants used by the C++ front end.
- `saved_scope` stores parser-wide scope state: namespace/class/template stacks, current access and language linkage, unevaluated/noexcept/ref-temp counters, class/function binding levels, OpenMP attribute queues, local specializations, and contract/lambda-related current-class pointers.
- `language_function` stores per-function C++ state: current `this`, EH spec block, constructor/destructor hidden parameters, return tracking, function-try/base-initializer flags, constexpr/error/cleanup flags, named labels, binding levels, and heuristic infinite-loop tracking.
- `lang_type` stores class-type semantic facts: special member availability/laziness/triviality, aggregate/POD/layout/literal properties, conversion/new/delete flags, base/vbase/vtable/typeinfo data, friend lists, member vectors, lambda/key-method slot, declaration lists, and Objective-C side data.
- `lang_decl` is a tagged union with base/min/function/namespace/parameter/decomposition variants. Its fields carry template info, access/friend/discriminator data, operator codes, constructor/destructor/thunk/coroutine/defaulted/deleted flags, namespace bindings, parameter levels/indexes, and structured-binding bases.
- Template state is represented by `tree_template_decl`, `tree_template_info`, `tree_constraint_info`, `template_parm_index`, template argument/parms macros, pack/fold accessors, specialization entries, and local-specialization maps.
- Expression/statement state is encoded in reused `tree` operands and language flags for calls, aggregate initialization, vector initialization, conversion expressions, target expressions, try/handler/cleanup/if/range-for/template-for nodes, OpenMP nodes, transaction expressions, reflection, splicing, and `requires` expressions.

## Dependencies

This chunk depends directly on GCC core and C-family headers: `tm.h`, `hard-reg-set.h`, `function.h`, `tristate.h`, `c-family/c-common.h`, `diagnostic.h`, and later `name-lookup.h`. It also requires `cp-tree.def`, `cp-trait.def`, and many tree codes/checkers generated or declared elsewhere in GCC.

The macros assume the layout and semantics of middle-end `tree` nodes from `tree.h`: `TREE_CODE`, `TREE_TYPE`, `TREE_OPERAND`, `TREE_LANG_FLAG_*`, `DECL_LANG_FLAG_*`, `TYPE_LANG_FLAG_*`, `TYPE_LANG_SLOT_1`, `DECL_INITIAL`, `DECL_CONTEXT`, `TYPE_CONTEXT`, `BINFO_*`, `TYPE_VALUES_RAW`, `TYPE_MIN_VALUE_RAW`, `TYPE_MAX_VALUE_RAW`, and related checking macros.

Many helpers referenced here are implemented outside the range or in other files: name lookup (`get_class_binding_direct`, `lookup_base`, `current_scope`), type comparison and qualifiers (`comptypes`, `cp_type_quals`, `same_type_ignoring_top_level_qualifiers_p`), overload/operator handling, coroutine accessors, vector allocation helpers, and module/template/class processing routines.

Platform and configuration dependencies include `ENABLE_TREE_CHECKING`, `GCC_VERSION`, `CHECKING_P`, assembler label constraints (`NO_DOT_IN_LABEL`, `NO_DOLLAR_IN_LABEL`), C++ library availability of `std::type_identity_t`, target ABI choices around vtables/vfields, and dialect flags such as `cxx_dialect`, `flag_hosted`, `flag_new_inheriting_ctors`, and `flag_noexcept_type`.

## Risks And Edge Cases

- This header multiplexes many meanings onto a small set of generic `tree` flags. Adding or reusing any `TREE_LANG_FLAG_*`, `TYPE_LANG_FLAG_*`, or `DECL_LANG_FLAG_*` bit risks collisions with existing semantics documented near the top of the chunk.
- `lang_type` and `lang_decl_base` have explicit size/streaming constraints. New flags must consider module streaming, PCH/GTY layout, and template instantiation copying.
- Several fields intentionally hold different meanings depending on node kind or flags, such as `lang_decl_min::template_info`, `lang_decl_min::access`, `lang_decl_fn::context`, `lang_decl_fn::u5`, and `lang_type::typeinfo_var`. Misusing an accessor on the wrong node kind can silently corrupt unrelated state in unchecked builds.
- Constructor/destructor clone and thunk macros depend on special identifier identity and declaration-chain conventions. Incorrect clone classification can affect ABI-visible entry points and vtable emission.
- Module flags are not stored consistently on `TEMPLATE_DECL` itself; they are documented as living on `DECL_TEMPLATE_RESULT`. Callers must use the intended accessors or risk stale module/export state.
- The overload iterators distinguish one-dimensional overloads from nested lookup-produced overloads. Using `ovl_iterator` where `lkp_iterator` is needed can miss declarations or trigger checking assertions.
- Template and pack macros assume precise nesting and vector shapes for `TREE_LIST` and `TREE_VEC` nodes. Off-by-one levels or incomplete argument packs can break substitution, deduction, diagnostics, and module streaming.
- Reflection and splice support reuses address-space bits and language flags, so it has limited encoded range and interacts with dependent expression wrappers.
- RAII sentinels restore global parser state in destructors; copying or extending their lifetime unexpectedly would produce hard-to-localize parsing or diagnostic behavior changes.
- The chunk ends in the middle of a larger header interface, so some flag families are only partially visible here, especially diagnostic/type-formatting support after `TFF_*`.

## Unresolved Cross-Chunk References

- The `strip_typedefs` flag family begins immediately after line 6754 and is not covered in this chunk.
- Most `extern` function prototypes for initialization, call building, conversions, class processing, declarations, templates, name lookup, modules, constexpr, coroutines, OpenMP, diagnostics, and mangling appear after this line range.
- Inline declarations such as `cp_expr_location`, `ovl_iterator::purview_p`, `ovl_iterator::exporting_p`, `ovl_iterator::remove_node`, `ovl_iterator::reveal_node`, hash functions, `release_tree_vector`, `cp_unevaluated` constructors/destructor, `local_specialization_stack`, and coroutine helper accessors are declared or referenced here but implemented elsewhere.
- The definitions and initialization order for `cp_global_trees`, `cp_traits`, `scope_chain`, `static_decls`, `keyed_classes`, initializer lists, and parser/class/template globals are outside this chunk.
- The complete API surface of `cp-tree.h` continues beyond this range; this report should be merged with later chunks before drawing per-file conclusions about all exported C++ front-end entry points.
