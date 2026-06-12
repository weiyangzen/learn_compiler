# Research: sources/gcc/gcc/cp/tree.cc

## Purpose

`tree.cc` is a large C++ frontend utility implementation file that centralizes GCC-specific operations on C++ tree nodes and C++ type trees during parsing and semantic analysis. Rather than serving one subsystem, it provides shared machinery for expression value-category classification, temporary/object initialization nodes, array/reference/qualified type construction, typedef stripping, inheritance and overload-set helpers, tree walking and structural comparison, placeholder/temporary rewriting, attribute registration and validation, and language-specific type traits such as POD, standard-layout, structural type, and unique object representation checks.

In practice, this file is a core semantic support layer for `cp/`: many other C++ frontend components rely on it to construct canonical tree forms, preserve C++-specific invariants, and answer language-rule questions that the language-independent middle end does not understand.

## Important APIs/Data Structures

The file exports a broad set of frontend helpers. The most important clusters are:

- Value category and expression handling:
  - `lvalue_kind`, `real_lvalue_p`, `lvalue_p`, `glvalue_p`, `obvalue_p`, `xvalue_p`, `bitfield_p`, `non_mergeable_glvalue_p`
  - `cp_stabilize_reference`, `cp_stabilize_bitfield_reference`
  - `rvalue`, `move`

- Temporary/object initialization construction:
  - `build_local_temp`, `is_local_temp`
  - `build_aggr_init_expr`, `build_cplus_new`
  - `build_vec_init_expr`, `expand_vec_init_expr`, `diagnose_non_constexpr_vec_init`
  - `build_target_expr_with_type`, `force_target_expr`, `get_target_expr`, `get_internal_target_expr`
  - internal helper `build_target_expr`

- Type construction and normalization:
  - `build_cplus_array_type`, `build_array_of_n_type`, `array_of_unknown_bound_p`, `array_of_runtime_bound_p`, `vla_type_p`
  - `cp_build_reference_type_for_mode`, `cp_build_reference_type`
  - `cp_build_qualified_type`, `cp_build_function_type`, `cv_unqualified`
  - `strip_typedefs`, `strip_typedefs_expr`
  - `cp_build_type_attribute_variant`, `cxx_copy_lang_qualifiers`, `cxx_type_hash_eq`

- Inheritance, overload, and name-tree helpers:
  - `copy_binfo`
  - hashed list helpers `hash_tree_cons`, `hash_tree_chain`
  - `build_qualified_name`
  - overload helpers `ovl_make`, `ovl_insert`, `ovl_skip_hidden`, `lookup_add`, `lookup_maybe_add`, `is_overloaded_fn`, `maybe_get_fns`, `get_fns`, `get_first_fn`, `ovl_scope`

- Structural rewriting, walking, and comparison:
  - `break_out_target_exprs` with internal walkers `bot_manip` and `bot_replace`
  - `replace_placeholders`, `find_placeholders`
  - `cp_walk_subtrees`, `cp_save_expr`
  - `cp_tree_equal`
  - debugging helpers `count_trees`, `verify_stmt_tree`

- Type-property and ABI-facing predicates:
  - `pod_type_p`, `layout_pod_type_p`, `std_layout_type_p`
  - `type_has_unique_obj_representations`
  - `zero_init_p`, `zero_init_expr_p`
  - `structural_type_p`
  - `special_function_p`

- Attribute integration:
  - attribute tables `cxx_gnu_attribute_table`, `std_attribute_table`, `internal_attribute_table`, `cxx_clang_attribute_table`
  - handlers such as `handle_init_priority_attribute`, `handle_abi_tag_attribute`, `handle_no_dangling_attribute`, `handle_annotation_attribute`, `handle_trivial_abi_attribute`
  - validation helpers `check_abi_tag_args`, `check_abi_tag_redeclaration`, `validate_trivial_abi_attribute`

Important file-local data structures include:

- `cplus_array_info` and `cplus_array_hasher`, which back `cplus_array_htab` for dependent array types that cannot use the language-independent canonical type hash.
- `list_proxy` and `list_hasher`, which back `list_hash_table` for canonicalized `TREE_LIST` chains.
- `bot_data`, which carries the remapping state used while cloning/rebinding `TARGET_EXPR` temporaries.
- `replace_placeholders_t`, which tracks the current object/subobject while replacing `PLACEHOLDER_EXPR`s.

## Control Flow

The file's control flow is organized around semantic transformations on tree nodes rather than one top-level pipeline.

Expression classification starts in `lvalue_kind`, which performs a large `TREE_CODE` dispatch. It peels wrappers such as reference references, reasons about special cases like `COMPONENT_REF`, `ARRAY_REF`, `COND_EXPR`, `CALL_EXPR`, and `TARGET_EXPR`, and returns a bitmask-style `cp_lvalue_kind`. Simpler predicates (`glvalue_p`, `xvalue_p`, `bitfield_p`) are thin wrappers over that classification.

Temporary construction flows through the initialization helpers. `build_aggr_init_expr` decides whether a constructor-like call should be reified as an `AGGR_INIT_EXPR`; `build_cplus_new` then validates completeness and abstractness, chooses or allocates a slot, and wraps the initialization in a `TARGET_EXPR` via `build_target_expr`. Array initialization follows the same pattern through `build_vec_init_expr` and later expansion by `expand_vec_init_expr`.

Type construction control flow is similarly layered. `build_cplus_array_type` first decides whether the result is dependent, then either consults the custom dependent-array hash table or delegates to `build_array_type` for non-dependent cases, then repairs variant chains, dependency bits, layout state, and constructor/destructor flags. `cp_build_reference_type_for_mode` extends the middle-end reference-type cache to support distinct rvalue-reference nodes linked off the lvalue-reference chain. `cp_build_qualified_type` contains the policy logic for how C++ qualifiers interact with arrays, references, function types, restrict, typedef-originated ill-formed qualifiers, and diagnostic flags.

Normalization flows through `strip_typedefs` and `strip_typedefs_expr`. These recurse over types and expressions, rebuilding only when some underlying component actually changes. The code preserves qualifiers and type-identity-relevant attributes, strips or reports others depending on flags, and recreates complex nodes such as function types, typename types, traits, pack expansions, constructors, and arbitrary expressions while maintaining C++-specific invariants.

Tree rewriting uses explicit walk/clone passes. `break_out_target_exprs` runs `cp_walk_tree` twice: `bot_manip` clones subtrees and records old-to-new mappings for artificial temporaries, `SAVE_EXPR`s, and `TARGET_EXPR` slots, then `bot_replace` patches remaining `VAR_DECL`, synthetic `this`, and deferred virtual-base conversions. `replace_placeholders` uses a separate walker to descend constructors and handled components while substituting `PLACEHOLDER_EXPR`s with the appropriate subobject reference.

Attribute control flow is declarative at first and diagnostic later. Static attribute tables register valid spellings and handlers. Each handler validates placement and argument shape, may normalize or re-route to GNU attributes, and can suppress attachment via `no_add_attrs`. Some attributes require post-definition validation, notably `validate_trivial_abi_attribute`, which removes the attribute after class completion if virtual bases, polymorphism, non-trivial base/member types, or deleted copy/move operations violate the intended ABI contract.

Finally, structural queries such as `pod_type_p`, `type_has_unique_obj_representations`, `zero_init_expr_p`, and `structural_type_p` perform recursive inspections over class members, base classes, array elements, or underlying scalar types and are used by many later semantic decisions outside this file.

## Dependencies

`tree.cc` depends on both GCC core tree infrastructure and many C++ frontend-specific facilities. The include list shows direct coupling to:

- core tree and type infrastructure: `tree.h`, `coretypes.h`, `tree-inline.h`, `tree-iterator.h`
- C++ frontend declarations and flags: `cp-tree.h`, `flags.h`
- lowering/build support: `gimple-expr.h`, `gimplify.h`, `stor-layout.h`, `convert.h`
- symbol/runtime support: `cgraph.h`, `stringpool.h`, `attribs.h`
- diagnostics and debugging: `print-tree.h`, `debug.h`, `selftest.h`

The file also relies heavily on globals and helper APIs defined elsewhere in `cp/`, such as `processing_template_decl`, `current_function_decl`, `current_class_ptr`, `input_location`, `cp_walk_tree`, `build_static_cast`, `finish_compound_literal`, `build_special_member_call`, `build_vec_init`, `build_cp_fntype_variant`, `type_dependent_expression_p`, `lazily_declare_fn`, and `decl_attributes`.

Several routines straddle frontend and middle-end assumptions. For example, reference-type construction extends middle-end reference caches, array-type construction must respect canonical type rules and layout timing, and constant-expression/builtin checks (`builtin_valid_in_constant_expr_p`) encode a frontend view of what the evaluator may legally accept.

## Integration Points

This file is a central integration layer for the C++ frontend.

- Parser and semantic analysis use its builders to create or normalize expressions and types in C++-specific form.
- Overload resolution, name lookup, and member access logic depend on helpers such as `is_overloaded_fn`, `ovl_*`, `build_qualified_name`, and the various type constructors.
- Default-argument handling and NSDMI processing rely on `break_out_target_exprs` and placeholder replacement so reused parse trees get fresh temporaries and correct `this`/base conversions.
- Type canonicalization, typedef stripping, and qualified-type construction feed directly into comparison, mangling, module streaming expectations, and ABI-sensitive type identity.
- Attribute parsing and class completion plug into the file's attribute tables and validators.
- Constant-evaluation, trait emulation, and library-facing semantic queries consume predicates like `pod_type_p`, `structural_type_p`, `type_has_unique_obj_representations`, and `zero_init_p`.
- Generic tree walkers use `cp_walk_subtrees` so C++-specific tree nodes are traversed correctly by otherwise generic infrastructure.

Because the file is so broad, it is effectively a contract boundary between C++ language semantics and the language-independent GCC tree machinery.

## Risks

The main risk is semantic centralization. Many unrelated front-end subsystems share this file, so behavior changes can have wide and non-obvious blast radius across parsing, overload resolution, constant evaluation, template instantiation, ABI decisions, and gimplification.

Several helpers depend on subtle invariants in tree shape or caching:

- `lvalue_kind` encodes many special C++ rules in one switch; missing a tree code or changing wrapper conventions can misclassify value categories.
- `build_cplus_array_type` must maintain custom canonicalization for dependent arrays while avoiding premature layout.
- `cp_build_reference_type_for_mode` piggybacks rvalue-reference nodes onto middle-end lvalue-reference chains; mistakes here could corrupt type reuse or canonical identity.
- `strip_typedefs` rebuilds rich type/expression graphs while selectively preserving attributes and qualifiers; incomplete handling can silently change diagnostics or type identity.
- `break_out_target_exprs` uses a shared remap table plus recursive cloning; aliasing mistakes would produce reused temporaries or stale references in default arguments.

The attribute subsystem has its own brittleness. Tables, handler validation rules, and follow-up validators must stay synchronized with parser behavior, class completion timing, and ABI expectations. The `"annotation "` and `"internal "` spellings in the internal tables also show that exact attribute naming conventions matter at the tree level.

Finally, many predicates are dialect-sensitive (`cxx98`, `cxx11`, `cxx14`, `cxx20`, `cxx26`) and therefore easy to regress when language-version conditionals are updated.

## Test/Build Signals

The file contains both explicit and implicit validation signals.

Explicit debug/build signals include:

- `verify_stmt_tree`, which detects circular statement-tree corruption.
- `count_trees`, which provides a rough complexity/debug metric.
- `gcc_assert` and `gcc_checking_assert` guards throughout type construction, placeholder replacement, and attribute validation.
- inclusion of `selftest.h`, indicating the file participates in GCC's checking/selftest-capable build configurations.

Practical regression signals should cover:

- value category classification for references, member access, calls, conditional expressions, and class prvalues;
- construction and reuse of `TARGET_EXPR`, `AGGR_INIT_EXPR`, and `VEC_INIT_EXPR` in ordinary code, default arguments, and NSDMI contexts;
- dependent and non-dependent array/reference/qualified type canonicalization;
- typedef stripping across functions, methods, typename types, traits, pack expansions, constructors, and expressions;
- overload set creation, lookup deduplication, and member/static function handling;
- standard/GNU/clang attribute parsing and follow-up validation, especially `init_priority`, `abi_tag`, `no_unique_address`, `annotation`, and `trivial_abi`;
- trait-style predicates such as POD, standard-layout, structural type, unique object representations, and zero initialization across language modes.

Successful C++ frontend builds across multiple dialects are especially important here because many code paths are only reachable under specific standard versions or template-dependent forms.
