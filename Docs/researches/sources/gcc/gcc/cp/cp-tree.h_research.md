# Research: sources/gcc/gcc/cp/cp-tree.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9c7473e1d8e3_0001: lines 1-6754
- chunk_0ea921996d9d_0002: lines 6755-9764

## Synthesized Findings

### chunk_9c7473e1d8e3_0001 lines 1-6754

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


### chunk_0ea921996d9d_0002 lines 6755-9764

# Chunk Research: chunk_0ea921996d9d_0002

Source path: `sources/gcc/gcc/cp/cp-tree.h`  
Line range: 6755-9764

## Scope And Role

This chunk is the final portion of GCC's C++ front-end umbrella header. It starts in the middle of the comments for diagnostic/type-printing flags, then defines parser-facing declaration structures, overloaded-operator metadata, template-instantiation state, module-state predicates, and a very large cross-file API surface for the C++ front end. The chunk ends with inline helper bodies, checking selftest declarations, the `/* -- end of C++ */` marker, and the closing `#endif` for `GCC_CP_TREE_H`.

Most declarations in this slice are not implementations. They are shared contracts between major C++ front-end implementation files such as `call.cc`, `class.cc`, `decl.cc`, `decl2.cc`, `error.cc`, `except.cc`, `init.cc`, `lex.cc`, `method.cc`, `module.cc`, `parser.cc`, `pt.cc`, `rtti.cc`, `search.cc`, `semantics.cc`, `tree.cc`, `typeck.cc`, `typeck2.cc`, `mangle.cc`, `cp-gimplify.cc`, `constraint.cc`, `constexpr.cc`, `coroutines.cc`, and `reflect.cc`.

## APIs And Data Declarations

Diagnostic/type formatting and typedef stripping:

- `TFF_*` bit flags at lines 6769-6785 control how declarations, expressions, and types are printed by diagnostics and dump utilities. The comment describing these flags begins before this chunk.
- `STF_USER_VISIBLE`, `STF_STRIP_DEPENDENT`, and `STF_KEEP_INJ_CLASS_NAME` at lines 6800-6802 control `strip_typedefs` and `strip_typedefs_expr` behavior declared later at lines 8758-8761.
- `TEMPLATE_TEMPLATE_PARM_TEMPLATE_DECL` at lines 6806-6809 extracts the underlying `TEMPLATE_DECL` from template-template parameters, special-casing `BOUND_TEMPLATE_TEMPLATE_PARM`.

Operator metadata:

- `enum ovl_op_flags`, `enum ovl_op_code`, and `struct ovl_op_info_t` at lines 6816-6856 define compact overloaded-operator classification.
- `ovl_op_info`, `ovl_op_mapping`, and `ovl_op_alternate` at lines 6858-6863 are global tables indexed by assignment-operator status, compressed operator code, and tree code.
- `OVL_OP_INFO`, `IDENTIFIER_OVL_OP_INFO`, `IDENTIFIER_OVL_OP_FLAGS`, `ovl_op_identifier`, `assign_op_identifier`, and `call_op_identifier` at lines 6868-6881 are accessors and aliases for the operator tables.

Parser declaration structures:

- `cp_cv_quals`, `virt_specifier`, `cp_virt_specifiers`, `cp_ref_qualifier`, and `cp_storage_class` at lines 6883-6932 model cv-qualifiers, member-function virt/ref qualifiers, and storage class.
- `enum cp_decl_spec` and `struct cp_decl_specifier_seq` at lines 6940-7022 store parsed declaration specifiers, primary type, attributes, explicit specifier, storage class, integer extension metadata, and bitfields that summarize invalid or notable parser states.
- `enum cp_declarator_kind`, `cp_parameter_declarator`, and `cp_declarator` at lines 7026-7142 model the nested declarator grammar before semantic analysis. `cp_declarator` is a tagged recursive structure with union arms for identifiers, functions, arrays, pointers/pointers-to-member, and references.

Template instantiation and builtins:

- `struct tinst_level` at lines 7145-7234 models the template-instantiation stack, including the original node or split tree-list data, module visibility bitmaps, instantiation location, pushed error count, error status, and a saturating reference count.
- `enum cp_built_in_function` at lines 7237-7249 enumerates C++ front-end builtins such as `__builtin_is_constant_evaluated`, integer packs, source location, constexpr diagnostics, and exception helpers.
- `decl_spec_seq_has_spec_p`, `type_of_this_parm`, and `class_of_this_parm` at lines 7251-7270 expose small helpers over parser decl-specifier state and `METHOD_TYPE` argument lists.
- `no_parameters` and dump ids at lines 7272-7281 expose shared parser/dump sentinel state.
- `enum class mce_value` plus `mce_unknown`, `mce_true`, and `mce_false` at lines 7283-7299 encode whether constexpr machinery should fold manifestly constant evaluation as true, false, or unknown.

Cross-file C++ front-end exports:

- Lines 7301-7456 declare overload resolution, calls, conversions, access diagnostics, default arguments, argument passing, copy elision, deprecation, and conversion helper APIs from `call.cc`. `access_failure_info` at lines 7378-7404 stores inaccessible member diagnostics and optional accessor fix-it data.
- Lines 7458-7550 declare class-layout, base conversion, class stack, special member, vtable, ABI-tag, and constructor/destructor clone APIs from `class.cc`.
- Lines 7551-7577 declare conversion APIs from `cvt.cc`.
- Lines 7579-7583 declare selected name lookup/scope helpers.
- Lines 7584-7712 declare declaration, scope, label, typename, namespace, function, enum, decomposition, array, builtin, aggregate-init, and local variable APIs from `decl.cc`.
- Lines 7714-7786 declare mangling records, member functions, fields, attributes, visibility/linkage, TLS wrapper, guard variable, and needed-decl APIs from `decl2.cc`.
- Lines 7788-7840 declare diagnostic stringification and dump APIs from `error.cc`, including `cxx_dump_pretty_printer`, `erroneous_templates`, and `seen_error`.
- Lines 7842-7869 declare exception handling APIs from `except.cc`.
- Lines 7870-7873 declare template-argument conversion helpers near the exception section.
- Lines 7875-7888 declare expression use-marking and `if consteval` wrapping APIs from `expr.cc`.
- Lines 7890-7898 declare friend handling APIs.
- Lines 7900-7942 declare initialization, `new`/`delete`, temporary, vtable initialization, constant-value, and flexible-array initialization APIs from `init.cc`.
- Lines 7944-7968 declare lexical/language-node allocation, frontend initialization/finalization, and module token hooks from `lex.cc`.
- Lines 7970-8014 declare thunk, special member synthesis, inheriting constructor, invoke, and trait-style method APIs from `method.cc`; `decl_specialization_friend_p` at lines 8016-8026 is an inline predicate for friend template specializations.
- Lines 8028-8133 declare module-state predicates and module processing APIs. `module_kind_bits` and the global `module_kind` at lines 8033-8047 drive inline predicates such as `module_p`, `named_module_p`, `module_exporting_p`, and `module_maybe_has_cmi_p`.
- Lines 8135-8137 declare optimization clone APIs.
- Lines 8139-8159 declare parser-facing range-for, OpenMP range-for, NSDMI, function-declarator, dummy lambda, and attribute chaining APIs.
- Lines 8161-8384 declare the template engine API from `pt.cc`, including access scopes, specialization state, placeholder/auto types, deduction, lookup, instantiation, pack handling, template argument comparison/hashing, candidate printing, dependency predicates, template instantiation stack push/pop, deduction guides, hidden friends, mergeable specializations, and reflection expansion statements. `candidate_context` at lines 8267-8275 is an abstract diagnostic-note hook for `print_candidates`.
- Lines 8386-8402 declare RTTI/typeid/dynamic-cast support.
- Lines 8404-8448 declare class hierarchy search, base/member lookup, access, DFS walking, baselinks, binfo utilities, and overriding exception-spec checks.
- Lines 8450-8722 declare semantic construction APIs: deferred access checking, statement builders, compound/asm/member/call/expression finishers, template and class finishers, OpenMP/OpenACC/transaction builders, traits, lambdas, captures, and selected builtins. `deferring_access_check_sentinel` at lines 8466-8480 is an RAII guard around deferred access scopes.
- Lines 8724-8888 declare core C++ tree utilities: language data freeing, type property predicates, typedef stripping, lvalue classification, minimal tree builders, overload set helpers, qualified names, function type variants, placeholder replacement, attribute tables, reference/qualified type builders, tree walking macros, linkage/storage duration, diagnostics, and annotation lookup.
- Lines 8890-8897 declare pretty-printer tree dump hooks from `ptree.cc`.
- Lines 8899-9080 declare type checking and expression construction APIs from `typeck.cc`, including complete-type checks, type comparison, sizeof/alignof, member access, pointer-to-member handling, function calls, overloaded operators, casts, assignments, cv/ref qualifiers, pointer compatibility, return checking, spaceship support, and fold expression helpers.
- Lines 9081-9178 declare typeck2 initialization and diagnostics, inline location helpers, incomplete-type diagnostics, readonly/abstract/narrowing checks, init digestion, scoped references, exception spec merging, and `cp_build_init_expr`.
- Lines 9180-9203 declare mangling APIs.
- Lines 9205-9206 declare tree dumping from `dump.cc`.
- Lines 9208-9216 declare C/ObjC-common hooks for alias sets, unused globals, tree sizes, diagnostics, type compatibility, and fallthrough.
- Lines 9218-9259 declare gimplification, OpenMP mapping, folding, source-location builtin, immediate function, consteval escalation, and invisible reference parameter APIs from `cp-gimplify.cc`.
- Lines 9261-9283 declare name-lookup hooks and the optional `cp_binding_oracle`, which lazily creates C bindings when requested.
- Lines 9285-9370 declare failed-constraint diagnostic state and C++20 constraints/concepts APIs, including constraint building, substitution, requires-expression construction/evaluation, subsumption caching/comparison, trait diagnostics, and failed type completion tracking. `diagnosing_failed_constraint` and `processing_constraint_expression_sentinel` are RAII state guards.
- Lines 9372-9373 declare logical subsumption.
- Lines 9375-9384 declare class access helpers and vtable verification APIs.
- Lines 9386-9494 declare constexpr evaluation APIs and state structures, including `constexpr_fundef`, constant-expression predicates/folders, `constexpr_ctx`-based evaluation, `value_cat`, constant-evaluation context accessors, and UID-sensitive constexpr RAII/checker objects.
- Lines 9496-9501 declare UBSan instrumentation hooks.
- Lines 9503-9517 declare coroutine finishers and module-only coroutine transform setters.
- Lines 9519-9544 declare reflection and splice APIs that integrate with constexpr evaluation and diagnostics.

Inline helper bodies and tail declarations:

- Lines 9548-9554 implement `ovl_first`, unwrapping `OVERLOAD` nodes to their first function.
- Lines 9556-9560 implement `type_unknown_p`.
- Lines 9562-9576 implement `named_decl_hash::hash` and `named_decl_hash::equal`, hashing either `BINDING_VECTOR_NAME` or `OVL_NAME`.
- Lines 9578-9583 implement `null_node_p` after stripping location wrappers.
- Lines 9585-9627 implement predicates for variable templates, concept declarations, concept checks, and retrieving a concept's prototype parameter.
- Lines 9629-9648 implement helpers that test/set `IMPLICIT_RVALUE_P` through automatic `REFERENCE_REF_P` dereference wrappers.
- Lines 9650-9671 implement constrained-auto and unevaluated-context predicates.
- Lines 9673-9692 define `push_access_scope_guard`, an RAII wrapper over `push_access_scope`/`pop_access_scope`.
- Lines 9694-9714 define `cexpr_str`, a non-copyable helper for extracting strings from constexpr values, owning an `XDELETEVEC` buffer.
- Lines 9716-9728 implement `extended_float_type_p` over `FLOATN_TYPE_NODE` and `bfloat16_type_node`.
- Lines 9730-9740 implement `name_independent_decl_p` for non-static, non-external variables or fields named `_`.
- Lines 9742-9749 declare diagnostic highlight color names.
- Lines 9751-9760 declare C++ selftests when `CHECKING_P`.

## Control Flow

The chunk has little runtime control flow because it is mostly declarations, but several inline functions and RAII objects encode behavior:

- Operator accessors are table lookups: tree codes are compressed through `ovl_op_mapping`, then used to index `ovl_op_info`; invalid/non-overloaded tree codes map to the error operator.
- `tinst_level::get_node` conditionally materializes a split `TREE_LIST` through the out-of-line `to_list`; `maybe_get_node` deliberately avoids materialization and returns `NULL_TREE` for split-list state.
- `type_of_this_parm` asserts that its input is a `METHOD_TYPE`, initializes a `function_args_iterator`, and returns the first function argument as the implicit `this` parameter type; `class_of_this_parm` returns its `TREE_TYPE`.
- Module predicates are simple bit tests over global `module_kind`; combined predicates such as `named_module_purview_p` and `module_maybe_has_cmi_p` compose those bit tests.
- `decl_specialization_friend_p` recognizes a narrow friend-specialization pattern by checking `FUNCTION_DECL`, `DECL_UNIQUE_FRIEND_P`, implicit instantiation, and that `DECL_TI_TEMPLATE` is not itself a `TEMPLATE_DECL`.
- Location helpers in `typeck2.cc` section fall back from unknown expression locations to a caller-supplied location or `input_location`; `cp_expr_location` switches over exceptional tree codes with custom location accessors before falling back to `EXPR_LOCATION`.
- `deferring_access_check_sentinel`, `push_access_scope_guard`, `diagnosing_failed_constraint`, `processing_constraint_expression_sentinel`, and UID-sensitive constexpr helpers rely on constructor/destructor pairing to restore compiler global state on scope exit.
- `ovl_first` loops through `OVERLOAD` nodes via `OVL_FUNCTION`.
- Concept and constrained-auto helpers are predicate chains over tree codes and template metadata.
- `extended_float_type_p` normalizes to the main type variant, then scans the configured `_FloatN`/`_FloatNx` node table and checks `bfloat16_type_node`.

Most larger control flow is out-of-line in the implementation files named by comments. This header exposes the call graph surface but not the internals of overload resolution, parsing, template substitution, semantic statement construction, constant evaluation, modules, or reflection.

## State

Global or shared state visible in this chunk includes:

- Overloaded-operator metadata tables: `ovl_op_info`, `ovl_op_mapping`, and `ovl_op_alternate`.
- Parser sentinels and dump ids: `no_parameters`, `class_dump_id`, `module_dump_id`, `raw_dump_id`, `coro_dump_id`, and `tinst_dump_id`.
- Diagnostic caches/state: `erroneous_templates`, `current_failed_constraint`, and `highlight_colors::percent_h`/`percent_i`.
- Module state: the global `module_kind`, module-state objects accessed via `get_module`, module import/visibility bitmaps, and module-origin metadata on declarations.
- RTTI state: `unemitted_tinfo_decls`.
- Template state: `processing_template_parmlist`, the instantiation stack represented by `tinst_level`, local specialization registries, subsumption cache APIs, and mergeable specialization registries.
- Constraint/constexpr state managed by RAII wrappers and context pointers: failed constraints, processing-constraint-expression state, `constexpr_fundef` table entries, fold/cv caches, immediate function escalation, and UID-sensitive evaluation state.
- The optional `cp_binding_oracle` function pointer, which is externally set to lazily synthesize bindings.

The data structures in this chunk are stateful contracts rather than isolated values. For example, `cp_decl_specifier_seq` bitfields are filled during parsing and consumed during semantic declaration construction; `cp_declarator` is a recursive parser product consumed by functions such as `start_decl`, `groktypename`, `grokmethod`, `grokfield`, and `start_function`; `tinst_level` is pushed and popped through `pt.cc` APIs and then consulted by diagnostics and modules.

## Dependencies

This chunk depends heavily on definitions from earlier parts of `cp-tree.h` and GCC core headers:

- GCC tree infrastructure: `tree`, `const_tree`, `TREE_CODE`, `TREE_TYPE`, `TREE_OPERAND`, `TREE_VALUE`, `TREE_VEC_ELT`, `TREE_LIST`, `NULL_TREE`, `TREE_CODE` enumerators, `ENUM_BITFIELD`, `BOOL_BITFIELD`, `GTY`, and garbage-collection annotations.
- C++ front-end macros and predicates defined earlier in the file: overload node accessors such as `OVL_FUNCTION`/`OVL_NAME`, template metadata such as `PRIMARY_TEMPLATE_P`, `DECL_TEMPLATE_RESULT`, `DECL_TI_TEMPLATE`, `DECL_INNERMOST_TEMPLATE_PARMS`, placeholder constraints, `STRIP_TEMPLATE`, `REFERENCE_REF_P`, `IMPLICIT_RVALUE_P`, and declaration predicates.
- Diagnostic and source-location types: `location_t`, `op_location_t`, `rich_location`, `diagnostics::context`, `diagnostics::kind`, `diagnostics::option_id`, and `pretty_printer`.
- Template and overload support types: `tsubst_flags_t`, `special_function_kind`, `access_kind`, `base_access`, `base_kind`, `overload_flags`, `tmpl_spec_kind`, `auto_deduction_context`, `unification_kind_t`, `spec_entry`, `conversion`, and `candidate_context`.
- GCC utility containers and memory helpers: `vec`, `va_gc`, `hash_map`, `hash_set`, `bitmap`, `simple_cache_map_traits`, `tree_decl_hash`, `HOST_WIDE_INT`, `HOST_WIDE_INT`, `temp_override`, and `XDELETEVEC`.
- OpenMP/OpenACC, coroutine, module, constexpr, reflection, and sanitizer enums or types declared elsewhere.
- `operators.def` is included at line 6833 to generate the compressed overloaded-operator code enumeration; changes to that file directly affect `OVL_OP_MAX` and table dimensions.

Implementation dependencies are organized by comments naming `.cc` files. This makes the header a central coupling point: a signature change here must match its implementation and all call sites across the C++ front end.

## Risks And Edge Cases

- The chunk begins mid-comment for the `TFF_*` flags; complete documentation for `TFF_PLAIN_IDENTIFIER` through part of `TFF_TEMPLATE_HEADER` is in the previous chunk.
- `ovl_op_code` is generated from `operators.def` and constrained by `STATIC_ASSERT (OVL_OP_MAX < (1 << 6))`; adding operators can break the packed `lang_decl_fn::ovl_op_code` assumption.
- `enum ovl_op_flags` intentionally reuses bit values: unary/delete both use `1`, binary/vector both use `2`, and allocation uses `4`. Misinterpreting these as one flat orthogonal flag set would be incorrect; the meanings depend on operator category.
- `cp_decl_specifier_seq` relies on zero initialization because `sc_none` must be zero and bitfields default false. Partially initialized instances can misrepresent parser state.
- `cp_declarator` uses a discriminated union manually keyed by `kind`. Accessing the wrong union arm or assuming `declarator` is non-null for `cdk_id`, `cdk_decomp`, or `cdk_error` would be unsafe.
- `tinst_level` has a compact `errors : 15` field and a saturating `refcount`. The comments explicitly accept conservative recursion limiting after error-count overflow; consumers must not assume exact counts after overflow or saturation.
- `type_of_this_parm` asserts `METHOD_TYPE`; callers must guard non-method function types before using it.
- Module predicates are inline reads of mutable global `module_kind`; stale or incorrectly updated bits can affect declaration visibility, CMI decisions, export state, mangling, and lazy binding.
- RAII sentinels in this chunk protect global compiler state. Bypassing them or copying non-copyable/owning helpers such as `cexpr_str` can leak state, double-free buffers, or leave access/constraint/constexpr state unbalanced.
- Many APIs take raw `tree` plus flag integers with defaulted `tsubst_flags_t`; wrong complain flags can turn diagnostics into silent substitution failures or vice versa.
- The `cp_walk_tree` and `cp_walk_tree_without_duplicates` macros bind GCC generic tree walking to `cp_walk_subtrees`. Replacing them with generic walkers can miss C++-specific subtrees.
- `cp_expr_location` handles a selected set of exceptional tree codes. New C++ tree codes with custom location storage need explicit maintenance or diagnostics may fall back to poor locations.
- `name_independent_decl_p` uses the literal identifier `_` and excludes static/external declarations. It is sensitive to language rules around unnamed/name-independent declarations and should not be generalized to all underscore-named declarations.
- The file ends in this chunk. Any missing or mismatched declaration above can affect every translation unit including `cp-tree.h`, so even small signature or inline-helper changes have high blast radius.

## Unresolved Cross-Chunk References

- The definitions of many macros, types, tree accessors, predicates, and enum types used here are in earlier chunks of `cp-tree.h` or in GCC core headers, including `named_decl_hash`, `cp_expr`, `reflect_kind`, `abstract_class_use`, `cp_identifier_kind`, `impl_conv_void`, `impl_conv_rhs`, and numerous tree node access macros.
- The full `TFF_*` flag comment starts before line 6755 and must be read from the previous chunk for complete flag descriptions.
- This chunk declares `tinst_level::to_list`, `tinst_level::free`, `access_failure_info` methods, `cxx_dump_pretty_printer` methods, RAII constructors/destructors, `cexpr_str` methods, and hundreds of front-end APIs without bodies. Their behavior must be resolved in the corresponding `.cc` files named by the local comments.
- `operators.def` controls part of `ovl_op_code` but is outside this source file.
- The `constexpr_ctx` structure is only forward declared here; its full layout and invariants are in `constexpr.cc` or related implementation context.
- There are no later chunks for this file after line 9764; cross-chunk resolution for this source path is backward to earlier `cp-tree.h` chunks, not forward.

