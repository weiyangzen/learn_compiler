# Research: sources/gcc/gcc/cp/reflect.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_35c0d5274725_0001: lines 1-8116
- chunk_5a9d1343c642_0002: lines 8117-9430

## Synthesized Findings

### chunk_35c0d5274725_0001 lines 1-8116

# Chunk Research: chunk_35c0d5274725_0001

Source path: `sources/gcc/gcc/cp/reflect.cc`
Line range: 1-8116

## Scope

This chunk contains the start and most of the implementation of GCC C++ front-end support for C++ reflection and `std::meta` metafunction constant evaluation. It covers initialization of reflection state, creation and validation of `REFLECT_EXPR` values, extraction of reflection and range arguments from consteval calls, construction of `std::meta::exception`, most `eval_*` handlers for reflection queries, type traits, template substitution, aggregate definition, member/base enumeration, access checks, extraction of reflected values back into C++ expressions, and the beginning of `process_metafunction`.

The chunk ends at line 8116 in the middle of the large `process_metafunction` switch, immediately after dispatching `METAFN_IS_CONCEPT`. The remaining switch cases, `splice`, consteval-only walking, annotation helpers, and trailing GTY include are outside this requested range.

## APIs And Data Contract

The visible public or cross-file APIs are:

- `init_reflection()`: initializes `meta_info_type_node` as `META_TYPE`, records its builtin spelling, and creates/caches the `std::meta` namespace in `std_meta_node`.
- `get_reflection(location_t, tree, reflect_kind)`: validates entities accepted by `^^`, resolves overload/template contexts when possible, normalizes injected-class-name and destructor handles, rejects local/capture/using/concept-check/block-scope-extern cases, and returns a constant `REFLECT_EXPR`.
- `get_null_reflection()` and `null_reflection_p()`: expose the unique null reflection, represented as `REFLECT_EXPR` with `unknown_type_node` handle.
- `maybe_update_function_parm(tree)`: maps old reflected parameter declarations back to the current `DECL_ARGUMENTS` chain after a function definition overwrites earlier parameter decls.
- `metafunction_p(tree)`: identifies consteval, user-provided, declaration-only `std::meta` functions as compiler-handled metafunctions.
- `direct_base_derived(tree)`: returns the derived type for a direct-base relationship represented by a `TREE_BINFO`.
- `dump_data_member_spec(pretty_printer *, tree)`: prints the synthetic data-member-description `TREE_VEC`.
- `process_metafunction(...)`: dispatches recognized `std::meta` calls during constant evaluation. This chunk includes argument/return validation and the switch cases through `METAFN_IS_CONCEPT`.

The core data contract is that a reflection is a `REFLECT_EXPR` of type `meta_info_type_node`; its `REFLECT_EXPR_HANDLE` stores the represented GCC `tree`, and `REFLECT_EXPR_KIND` disambiguates categories that share the same handle shape, such as values, objects, parameters, base relationships, annotations, and data member descriptions. Synthetic data member descriptions are stored as `TREE_VEC` values with slots `(type, name, alignment, bit_width, no_unique_address, annotations...)` and are reflected with `REFLECT_DATA_MEMBER_SPEC`.

Metafunction call metadata comes from `metafns.h` through `metafn_lookup::find`, `metafn_info`, `METAFN_KIND_ARG`, `METAFN_KIND_RET`, and `metafn_code`. This file trusts that metadata to decide which call arguments to evaluate as `info`, reflection ranges, ordinary input ranges, template parameters, `std::size_t`, `std::meta::operators`, `access_context`, or `data_member_options`.

## Control Flow

Reflection creation starts in `get_reflection`: it strips location wrappers, rejects operands prohibited by reflection wording, resolves non-dependent overload and template-id contexts, marks variable reads to suppress unused warnings, canonicalizes injected-class names to main variants, lazily resolves destructor syntax, rejects block-scope externs, and finally wraps the accepted handle with `get_reflection_raw`.

Metafunction evaluation starts in `process_metafunction`. It looks up the function name in the generated metafunction table, validates the return type, evaluates up to three arguments according to the table's argument kinds, extracts `REFLECT_EXPR_HANDLE` and `REFLECT_EXPR_KIND` where needed, then switches on `minfo->code`. The visible dispatch covers operator/name/display/source/type/object/constant queries; access/storage/linkage/parent/template/function/member predicates; class/namespace member enumeration; aggregate and data-member synthesis; reflection type traits; library-backed type traits; type transformations; and annotation queries up to `METAFN_IS_CONCEPT`.

Many `eval_*` handlers are simple tree predicates returning `boolean_true_node` or `boolean_false_node`, but several have deeper flows:

- `get_range_elts` evaluates range arguments for `vector<info>`, constant strings, and constant arrays. It first tries `std::ranges::contiguous_range` with `ranges::data`/`size` and direct extraction from string or constructor trees, then falls back to iterating `begin != end`, dereferencing, and incrementing through constant evaluation.
- `eval_constant_of` routes annotations directly to their underlying constant; array types to a synthesized `reflect_constant_array` call; function types to `eval_reflect_function`; and other valid splice arguments to `eval_reflect_constant`.
- `eval_data_member_spec` decodes `std::meta::data_member_options` by member names, evaluates optionals, translates string/u8string names into source identifiers, validates bit-field/alignment/no-unique-address rules, evaluates annotation constants, and returns a reflected synthetic `TREE_VEC`.
- `eval_define_aggregate` validates an incomplete unqualified class and a vector of data member specs, checks duplicate names and consteval-block/scope constraints, optionally handles class template specialization state, pushes the class, builds `FIELD_DECL`s from specs, attaches attributes/annotations, and finishes the struct.
- `eval_is_accessible`, `class_members_of`, `class_bases_of`, and the `eval_*members_of` wrappers build accessible reflection vectors while respecting class completeness, access context, lazy special member declarations, artificial/cloned members, lambda restrictions, and declaration order.
- `eval_extract` chooses between extracting references, pointers/pointers-to-members/functions, or ordinary values via `constant_of`, then validates type compatibility before constructing the C++ expression.

Exceptions from metafunction wording are modeled by building `std::meta::exception` objects and setting `jump_target` through `cxa_allocate_and_throw_exception`. In quiet constexpr contexts, many failures suppress diagnostics and instead mark `non_constant_p`.

## State

The chunk initializes and mutates several global or long-lived front-end states:

- `meta_info_type_node` is created and completed in `init_reflection`.
- `std_meta_node` caches the `std::meta` namespace.
- `null_reflection` is a GTY-rooted singleton reflection of `unknown_type_node`.
- `meta_operators[2][OVL_OP_MAX]` lazily maps GCC overloaded-operator IDs and assignment-operator status to `std::meta::operators` enumerator values.
- `current_function_decl`, access scopes, namespace stacks, `TYPE_BEING_DEFINED`, `TYPE_FIELDS`, class BINFO state, and lazy special member declarations are temporarily consulted or modified during reflection evaluation.
- `non_constant_p`, `overflow_p`, and `jump_target` are threaded through almost all constexpr evaluator paths and are the main error/exception propagation state.

Important represented-state categories are encoded in `reflect_kind`: null/ordinary reflections, object/value reflections, function parameters, annotations, direct base relationships, and data-member specs. The chunk frequently strips typedefs for semantic operations but preserves aliases where the metafunction wording requires alias-sensitive answers, such as `is_type_alias`, `has_template_arguments`, and `dealias`.

## Dependencies

This code depends heavily on GCC C++ front-end tree infrastructure from `cp-tree.h`, constant evaluation helpers, name lookup, template instantiation, class layout, overload resolution, and diagnostics. It also uses `stringpool.h` identifiers, pragma/parser state through `parse_in`, attributes, gimplification utilities such as `unshare_expr`, and generated metafunction metadata from `metafns.h`.

Standard-library declarations are assumed to be visible and structurally compatible in several places: `std::meta::info`, `std::meta::exception`, `std::meta::operators`, `std::meta::access_context`, `std::meta::data_member_options`, `std::vector`, `std::array`, `std::ranges::{begin,end,data,size,range_value_t,range_reference_t,contiguous_range}`, `std::source_location`, `std::tuple_size`, `std::tuple_element`, `std::variant_size`, `std::variant_alternative`, and library traits such as `is_invocable_r`, `is_swappable`, `common_type`, `invoke_result`, and `unwrap_reference`.

The chunk also depends on lower-level helper APIs not defined here, including `convert_reflect_constant_arg`, `check_splice_expr`, `get_template_parm_object`, `mangle_template_parm_object`, `reflection_mangle_prefix` behavior implied by annotation filtering, `metafn_lookup`, access-control helpers, class completion/layout routines, trait builtins, and module lazy loading.

## Risks And Edge Cases

The reflection handle contract is sensitive to `reflect_kind`. The same underlying `tree` can mean different reflection categories, and several predicates intentionally distinguish `^^param` from `parameters_of(...)[i]`, structured binding variables from their underlying variables, objects from values, and base relationships from their base type. Losing or defaulting the kind would change observable `std::meta` behavior.

`get_range_elts` is a high-risk parser/evaluator bridge. It assumes usable `std::ranges` customization point objects, handles both contiguous and iterator paths, decodes constructors with explicit indexes/ranges, treats string literals specially, and constructs empty `std::array<T,0>` values. Bugs here would affect reflection ranges, `reflect_constant_string`, `reflect_constant_array`, `data_member_spec` annotations, and exception UTF conversion.

Several routines inspect library implementation layout rather than only semantic APIs. `eval_source_location_of` expects `std::source_location` to have one pointer-like aggregate field after `__impl` support is found, `eval_access_context_current` expects exactly two reflection fields, and `eval_data_member_spec` expects named fields inside `data_member_options` and its name variant. Library ABI or implementation changes can break these checks.

Aggregate definition mutates class state during constexpr evaluation. `eval_define_aggregate` has many constraints around incomplete classes, current consteval block scope, template specialization processing, duplicate member names, alignments, bit-fields, and injected annotations. Any missed cleanup or wrong scope comparison could leave partially defined front-end state.

Access checks are subtle because they simulate a program point by pushing namespace or access scopes, then use `accessible_p` or `accessible_base_p`. Incorrect push/pop balance or designating-class normalization could leak access state or produce wrong answers for private/protected members, anonymous aggregates, or bases.

Diagnostics and constant-evaluation behavior are intertwined. Many handlers return `NULL_TREE`, `call`, `error_mark_node`, a boolean node, or a thrown exception depending on quiet mode, disabled exceptions, template processing, or `jump_target`. Callers must check all state flags in the right order.

The chunk boundary cuts through `process_metafunction`; later switch cases may affect the same local variables and shared validation logic. This report only covers dispatch behavior visible through line 8116.

## Unresolved Cross-Chunk References

The remaining part of `process_metafunction` after line 8116 is outside this chunk. It continues dispatch for additional metafunction codes beginning with `METAFN_IS_VALUE`, so the complete dispatch table and any final `not_found` behavior past that point must be read from the next chunk.

The definitions of `splice`, consteval-only analysis, splice-scope construction, annotation helpers, and the `gt-cp-reflect.h` GTY include are also outside this range and are needed for a complete per-file model.

Several core helpers and metadata are referenced but not defined in this chunk: the generated contents of `metafns.h`, `convert_reflect_constant_arg`, `check_splice_expr`, template parameter object mangling, annotation lookup/storage conventions, and many GCC C++ front-end helpers for templates, access control, source locations, and constant evaluation.

The standard library declarations whose shapes are assumed here are not present in this source file. Cross-checking libstdc++ headers for `std::meta` experimental types, `std::source_location`, ranges CPOs, and type traits is necessary to verify the layout-sensitive code paths.


### chunk_5a9d1343c642_0002 lines 8117-9430

# Chunk Research: chunk_5a9d1343c642_0002

Source path: `sources/gcc/gcc/cp/reflect.cc`
Line range: 8117-9430

## Scope

This chunk starts in the tail of the reflection metafunction dispatcher and runs through the end of `reflect.cc`. It covers many `std::meta` query and type-trait metafunction cases, special library metafunction gates, reflection splicing, consteval-only type/use checks, reflection equality, splice validity predicates, splice-scope construction, dependent-splice detection, reflection mangling prefix selection, and the final `reflection_function_template_p` helper.

The first visible block begins inside a `switch (minfo->code)` whose function header, local setup, and earlier cases are in the previous chunk. Visible cases depend on locals already initialized before line 8117, including `loc`, `ctx`, `h`, `h1`, `hvec`, `kind`, `expr`, `call`, `type`, `rettype`, `ident`, `minfo`, `non_constant_p`, `overflow_p`, `jump_target`, and `fun`.

## APIs And Entry Points

Externally declared APIs implemented or completed here:

- `splice(tree refl)`: converts a constant `std::meta::info` expression into its reflected compiler entity, returning `SPLICE_EXPR` for instantiation-dependent operands.
- `consteval_only_p(tree t)`: reports whether a type, declaration type, or `TREE_VEC` contains reflection/consteval-only type state.
- `check_out_of_consteval_use(tree expr, bool complain = true)`: detects or diagnoses consteval-only expressions/variables used outside immediate or manifestly constant-evaluated contexts.
- `compare_reflections(tree lhs, tree rhs)`: implements semantic equality for reflection constant evaluation.
- `valid_splice_type_p(const_tree)`, `valid_splice_scope_p(const_tree)`, and `valid_splice_for_member_access_p(const_tree, bool)`: parser/semantic predicates for splice results in type, scope, and member-access contexts.
- `check_consteval_only_fn(tree decl)`: enforces CWG 3115 for functions of consteval-only type.
- `check_splice_expr(location_t, location_t, tree, bool, bool, bool, bool, bool)`: validates a splice-expression result and optionally emits diagnostics/fix-its.
- `make_splice_scope(tree expr, bool type_p)`: creates a `SPLICE_SCOPE` type wrapper with `SPLICE_SCOPE_EXPR` and `SPLICE_SCOPE_TYPE_P`.
- `dependent_splice_p(const_tree)`: recognizes `SPLICE_EXPR` and template-id forms whose template operand is a `SPLICE_EXPR`.
- `reflection_mangle_prefix(tree refl, char prefix[3])`: maps a reflection kind/entity to a two-letter mangling prefix and returns the entity/operand that `mangle.cc` should encode.
- `reflection_function_template_p(const_tree x)`: tests whether a reflected callable names a function template after unwrapping baselink/overload forms.

Internal helpers/state in this range:

- `static GTY((cache)) type_tree_cache_map *consteval_only_class_cache`: caches class-type results for `consteval_only_p_walker::walk`.
- `struct consteval_only_p_walker`: recursive classifier with `class_seen`, `class_depth`, and `optimistic_p` state.
- `static tree check_out_of_consteval_use_r(...)`: `cp_walk_tree` callback for invalid consteval-only uses.
- `static GTY(()) int annotation_idx`: process-global annotation mangling index assigned lazily during reflection mangling.

## Metafunction Dispatch Tail

Lines 8117-8527 continue a large `METAFN_*` dispatch table. Most cases are thin adapters from library metafunction identifiers to `eval_*` helpers defined earlier in `reflect.cc`.

The visible dispatch covers:

- Reflection category/member predicates: `is_value`, `is_object`, `is_structured_binding`, `is_class_member`, `is_namespace_member`, static/nonstatic member checks, base checks, parent checks, template argument checks, and annotation checks.
- Entity extraction/listing: `parent_of`, `dealias`, `template_of`, `template_arguments_of`, `parameters_of`, `variable_of`, `return_type_of`, `members_of`, `bases_of`, data-member lists, subobjects, enumerators, and annotations.
- Access/visibility aggregate checks: `is_accessible`, inaccessible nonstatic data members, inaccessible bases, and inaccessible subobjects.
- Current-context reflection: `current_function`, `current_class`, and `current_namespace`.
- Layout/introspection values: `offset_of`, `size_of`, `alignment_of`, `bit_size_of`, `rank`, and `extent`.
- Reflection construction and mutation-like operations: `extract`, `can_substitute`, `substitute`, `reflect_constant`, `reflect_object`, `reflect_function`, `reflect_constant_string`, `reflect_constant_array`, `data_member_spec`, `is_data_member_spec`, and `define_aggregate`.
- A large set of type traits and transformations corresponding to standard type traits: fundamental type tests, cv/reference/pointer transformations, constructible/assignable/swappable/destructible/nothrow/trivial traits, relationship traits, invocability traits, `common_type`, `common_reference`, `underlying_type`, `invoke_result`, reference unwrapping, tuple/variant metadata, and `type_order`.

Special dispatch cases are guarded by the declaring class name of `fun`:

- `METAFN_ACCESS_CONTEXT_CURRENT` only calls `eval_access_context_current` when the metafunction is a member of a class whose type name is `access_context`; otherwise it falls through to `not_found`.
- `METAFN_EXCEPTION__S_EXCEPTION_CVT_TO_UTF8` and `METAFN_EXCEPTION__S_EXCEPTION_CVT_FROM_UTF8` only call `eval_exception__S_exception_cvt_tofrom_utf8` for members of `exception`, passing a `to_utf8` boolean based on `minfo->code`; otherwise they fall through to `not_found`.

## Splice Control Flow

`splice` first preserves earlier errors and dependent operands. For an instantiation-dependent reflection expression, it builds an unevaluated `SPLICE_EXPR` via `build_nt` and defers resolution.

For non-dependent operands, it enforces the standard converted-constant-expression requirement by converting to `meta_info_type_node`, then either folding a non-dependent template expression or fully constant-evaluating it. It rejects non-`REFLECT_EXPR` results and null reflections with diagnostics.

A parameter reflection of kind `REFLECT_PARM` is rejected here rather than in `check_splice_expr`, because the later checker has only the spliced entity and not the `reflect_kind`. If the parameter belongs to `current_function_decl`, the diagnostic suggests applying `std::meta::variable_of` before splicing.

Before returning the entity, `splice` calls `mark_used` on the reflected handle because splicing brings an unevaluated-world entity into a potentially evaluated context. Function templates are normalized into `OVERLOAD` form with `ovl_make`, matching lookup behavior expected by parser and semantic code.

## Consteval-Only Classification And Use Checking

`consteval_only_p` is gated by `flag_reflection`. It accepts either a type, a declaration/expression whose `TREE_TYPE` should be classified, or a `TREE_VEC` whose elements are recursively classified. Dependent types, null types, and error types return false.

`consteval_only_p_walker::walk` classifies:

- Reflection types as definitely consteval-only.
- Pointers/references, arrays, function return types, function parameter types, and pointer-to-member class/pointed-to types recursively.
- Record and union fields recursively, with `consteval_only_class_cache` used for completed class results.

For classes, incomplete lambda types return `unknown` so checking can wait until lambda capture pruning has run. Recursive class graphs are handled with `class_seen`, `class_depth`, and an optimistic false assumption for already-seen unknown classes. True results are cached immediately. False results are cached only when not compromised by a nested optimistic assumption.

`check_out_of_consteval_use_r` is a `cp_walk_tree` callback that prunes types, non-reflection unevaluated operands, `INIT_EXPR`, `DECL_EXPR`, `USING_STMT`, and `BLOCK`. It also treats immediate invocations as manifestly constant-evaluated subcontexts, expands `DECL_VALUE_EXPR` for variables, manually handles `BIND_EXPR`, and handles `if consteval`/`if constexpr` by walking only the runtime-relevant subtrees.

After pruning, the callback calls `consteval_only_p`. A consteval-only expression is accepted if the current function is already immediate. If `current_function_decl` is immediate-escalating, it calls `promote_function_to_consteval` and suppresses an error. Otherwise it returns the offending tree to the public wrapper.

`check_out_of_consteval_use` skips all work when reflection is disabled, inside an immediate context, for null expressions, or for top-level `constexpr` variables. In diagnose mode it emits either a targeted "consteval-only variable not declared constexpr" diagnostic with an `add constexpr` note, or a generic consteval-only expression diagnostic.

## Reflection Equality

`compare_reflections` unwraps nested `REFLECT_EXPR` layers while requiring matching `REFLECT_EXPR_KIND` values at every layer. It then resolves nondeduced contexts and normalizes function-template overload wrapping with `maybe_get_first_fn`.

Special cases override raw tree equality:

- `REFLECT_PARM` compares updated function-parameter nodes through `maybe_update_function_parm`.
- `REFLECT_DATA_MEMBER_SPEC` compares type spelling sensitivity (`typedef_variant_p`), type identity via `same_type_p`, fixed vector slots, integer constants, length, and recursively compares reflected annotation/template-argument slots from index 5 onward.
- `REFLECT_ANNOTATION` compares `TREE_VALUE` identity.
- `REFLECT_BASE` compares pointer identity.
- Type reflections compare typedef variants by identity so `^^int`, `^^A`, and `^^B` can remain distinct when aliases are involved; non-typedef type pairs use `same_type_p`, especially for function type reflections.

All other reflections fall back to `cp_tree_equal`.

## Splice Validation Predicates

`valid_splice_type_p` currently accepts only `TYPE_P(t)`, even though the comment quotes wording involving class and alias templates. Earlier parser code can turn class/alias templates into placeholders before calling this predicate.

`valid_splice_scope_p` accepts class types, enum types, namespace declarations, and already-deferred `SPLICE_SCOPE` nodes.

`valid_splice_for_member_access_p` accepts field, variable, const, function, reflected function-template, and variable-template results. With `decls_only_p == false`, it also accepts `BASELINK`, `TEMPLATE_ID_EXPR`, and `TREE_BINFO` forms needed by class member access parsing.

`check_splice_expr` validates expression-context splices. It rejects type, namespace, and type-declaration results with diagnostics, including a `typename` fix-it when the splice began at a known location. It also rejects constructors/destructors, unnamed bit-fields, implicit references to nonstatic class members outside address/member-access contexts, type templates used through `.` or `->`, invalid member-access splice categories, invalid address-taking of anonymous union members, local automatic variables that would cross lambda/ODR boundaries, annotations, and data member specifications.

When `template_p` is set, `check_splice_expr` enforces two related rules: plain `template [:R:]` must designate a function template unless dependent, while `template [:R:]<...>` must not designate a type template and must be a function/variable template, template-id, template specialization with template info, or dependent splice. This is guarded by a checking assertion after diagnostics.

`dependent_splice_p` and `make_splice_scope` support parser deferral: dependent `[:...:]` and `[:...:]<...>` constructs can be packaged as `SPLICE_EXPR`/`SPLICE_SCOPE` until template instantiation supplies a concrete entity.

## Reflection Mangling

`reflection_mangle_prefix` is the bridge used by `mangle.cc::write_reflection`. It maps a reflection handle and kind to a two-character prefix and returns the operand to mangle, or `NULL_TREE` when the prefix is self-contained.

Visible prefixes include:

- `nu` for `unknown_type_node`.
- `vl`, `ob`, `vr`, `sb`, `fn`, `pa`, `en` for values, objects, variables, structured bindings, functions, parameters, and enumerators.
- `an` for annotations, assigning a stable `annotation_idx` into `TREE_PURPOSE(TREE_VALUE(h))` lazily; `void_node` marks annotations that should appear in a `variable_of` list and receives a signed index.
- `ta`, `ty`, `dm`, `un` for type aliases, types, nonstatic data members, and unnamed bit-fields.
- `ct`, `ft`, `vt`, `at`, `co` for class/function/variable/alias templates and concepts.
- `na`, `ns`, `gs` for namespace aliases, namespaces, and the global namespace.
- `ba`, `ds`, `tt`, and `de` for base-class reflections, data member specs, template-template parameters, and unresolved dependent reflections.

The order matters: concrete predicates are checked before the fallback `uses_template_parms(h)` case. The comment notes this is because some dependent handles, such as `TREE_BINFO`, are not tolerated by generic constant-expression handling. Any unclassified non-dependent reflection reaches `gcc_unreachable`.

## State And Side Effects

- The metafunction dispatch mutates constant-evaluation state through called `eval_*` helpers, including `non_constant_p`, `overflow_p`, and `jump_target` where passed by pointer/reference.
- `splice` emits diagnostics, marks reflected declarations used, folds/evaluates constants, and normalizes function-template handles.
- `consteval_only_class_cache` stores boolean tree nodes for class-type classification and is garbage-collected through GTY.
- `check_out_of_consteval_use_r` may promote `current_function_decl` to consteval through `promote_function_to_consteval`.
- `check_splice_expr` may call `process_outer_var_ref`, which can perform capture/ODR analysis even though this wrapper suppresses its normal diagnostic in the rejected path.
- `reflection_mangle_prefix` mutates annotation tree metadata by assigning `TREE_PURPOSE` indices and increments global `annotation_idx`.
- The chunk ends with `#include "gt-cp-reflect.h"`, so GTY state here participates in generated GC marking.

## Dependencies

This code depends on reflection-specific macros and helpers established elsewhere in `reflect.cc` and headers: `REFLECT_EXPR_P`, `REFLECT_EXPR_KIND`, `REFLECT_EXPR_HANDLE`, `REFLECTION_TYPE_P`, `REFLECT_PARM`, `REFLECT_DATA_MEMBER_SPEC`, `REFLECT_ANNOTATION`, `REFLECT_BASE`, `annotation_p`, `null_reflection_p`, and many `eval_*` helpers.

It also depends on broad C++ front-end infrastructure:

- Constant evaluation and template handling: `build_converted_constant_expr`, `fold_non_dependent_expr`, `cxx_constant_value`, `instantiation_dependent_expression_p`, `processing_template_decl`, `get_template_innermost_arguments`, `resolve_nondeduced_context`, `uses_template_parms`, and `dependent_type_p`.
- Tree and declaration predicates: `TYPE_P`, `DECL_P`, `VAR_P`, `TREE_CODE`, `TREE_TYPE`, `TREE_VEC_ELT`, `TREE_VEC_LENGTH`, `CLASS_TYPE_P`, `RECORD_OR_UNION_TYPE_P`, `FUNC_OR_METHOD_TYPE_P`, `TYPE_PTRMEM_P`, `COMPLETE_TYPE_P`, `LAMBDA_TYPE_P`, and many declaration predicates.
- Parser and semantic consumers in other files call these APIs, notably `parser.cc` for splice parsing/validation, `pt.cc` for template-time splice handling, `constexpr.cc` and `tree.cc` for reflection comparison, `cp-gimplify.cc`/`decl*.cc`/`call.cc`/`search.cc` for consteval-only enforcement, and `mangle.cc` for reflection mangling.
- Diagnostic and location helpers: `error_at`, `inform`, `auto_diagnostic_group`, `rich_location`, `inform_tree_category`, `cp_expr_loc_or_input_loc`, and `DECL_SOURCE_LOCATION`.

## Risks And Edge Cases

- The chunk starts mid-switch, so the invariant that `h`, `kind`, `hvec`, `call`, and related locals are valid for each `METAFN_*` case must be checked in the preceding chunk.
- Dispatch entries are thin wrappers, so signature mismatches or missing `non_constant_p`/`overflow_p` forwarding can create subtle constant-evaluation differences between similar traits.
- `splice` only rejects `REFLECT_PARM` after constant evaluation. Other invalid categories rely on later context-specific checks, so callers must remember to run the appropriate `check_splice_*` predicate.
- `valid_splice_type_p` is narrower than the standard wording quoted in its comment. That may be intentional because parser code handles template placeholders first, but it is a cross-function invariant.
- `consteval_only_p` returns false for dependent types, so errors involving dependent consteval-only types are deferred and must be caught after instantiation.
- The class recursion algorithm intentionally makes optimistic false assumptions for mutually recursive unknown classes. Incorrect cache insertion under optimism would hide consteval-only fields; the current code avoids false caching for nested optimistic cases.
- `check_out_of_consteval_use_r` has many pruning rules. Adding new tree codes that introduce evaluated subexpressions may require extending this walker to avoid false negatives or false positives.
- `check_splice_expr` uses `DECL_TYPE_TEMPLATE_P(t)` and other declaration predicates after earlier category checks; dependent or malformed trees must be filtered before reaching those assumptions.
- `reflection_mangle_prefix` has a mutable annotation-index side effect during mangling, so mangling order and annotation list construction must remain deterministic.
- `reflection_function_template_p` assumes `MAYBE_BASELINK_FUNCTIONS` and `OVL_FIRST` are valid for its input. Callers generally pass callable or template-like trees; arbitrary non-overload trees could trip lower-level assumptions.

## Unresolved Cross-Chunk References

- The preceding chunk defines the containing metafunction processor, the first half of the `switch`, local variable initialization, `not_found` handling, and most `eval_*` helper implementations referenced by lines 8117-8527.
- Earlier `reflect.cc` code constructs reflection handles and categories consumed by `splice`, `compare_reflections`, and `reflection_mangle_prefix`; this report only sees their consumers.
- Parser behavior around `cp_parser_splice_specifier`, `cp_parser_splice_expression`, and `cp_parser_splice_type_specifier` determines which `check_splice_expr`, `valid_splice_type_p`, and `make_splice_scope` paths are reachable.
- Template instantiation behavior for deferred `SPLICE_EXPR` and `SPLICE_SCOPE` nodes is outside this chunk, especially `pt.cc` handling.
- The exact mangling grammar and operand encoding lives in `mangle.cc`; this chunk only selects the prefix and returned operand.
- Generated GC support for `consteval_only_class_cache` and `annotation_idx` is included by `gt-cp-reflect.h`, whose generated contents are outside the source range.

