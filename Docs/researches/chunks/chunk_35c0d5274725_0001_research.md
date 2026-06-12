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
