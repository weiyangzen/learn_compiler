# Research: sources/gcc/gcc/c-family/c-attribs.cc

## Purpose

`c-attribs.cc` is GCC's machine-independent attribute handling layer for C-family front ends. It declares the common attribute tables (`c_common_gnu_attributes`, `c_common_clang_attributes`, `c_common_format_attributes`), defines mutual-exclusion rules between attributes, validates attribute arguments, and implements a large set of handlers that either mutate GCC tree nodes directly or reject/normalize attribute applications before later compilation phases consume them.

At a high level, this file sits between parsing and later semantic/codegen consumers: it translates parsed attribute syntax into canonical tree metadata on declarations and types, reports misuse early, and exposes helper queries such as `has_attribute`.

## Important APIs/Data Structures

### Attribute registries

- `const struct attribute_spec c_common_gnu_attributes[]`
- `const struct attribute_spec c_common_clang_attributes[]`
- `const struct attribute_spec c_common_format_attributes[]`
- `const struct scoped_attribute_specs c_common_*_attribute_table`

These tables are the main public data definitions in the file. Each entry declares attribute name, arity, applicability (`decl_req`, `type_req`, `fn_type_req`), whether it affects type identity, the handler callback, and an optional exclusion table.

### Exclusion tables

- `attribute_spec::exclusions` arrays such as `attr_aligned_exclusions`, `attr_cold_hot_exclusions`, `attr_alloc_exclusions`, `attr_target_clones_exclusions`

These encode mutually exclusive attribute combinations and are attached to `attribute_spec` entries so generic attribute application code can reject invalid combinations consistently.

### Core helper routines

- `attribute_takes_identifier_p(const_tree attr_id)`: decides whether the parser should treat an attribute argument as a plain identifier instead of looking it up.
- `positional_argument(...)`: validates attribute arguments that refer to function parameter positions, checks prototype/arity/type expectations, and rewrites accepted positions into canonical constants.
- `validate_attr_args(...)` and `validate_attr_arg(...)`: reject redeclarations that repeat the same attribute name with conflicting argument values.
- `decl_or_type_attrs(tree node)`: fetches the relevant attribute chain from a decl or type.
- `validate_attribute(...)`: partial validator used by `has_attribute`.
- `has_attribute(...)`: evaluates `__builtin_has_attribute`-style queries by checking attached attributes and a subset of tree-encoded flags.

### Tree and attribute mutation patterns

The handlers work on GCC `tree` nodes and often mutate:

- `DECL_ATTRIBUTES` / `TYPE_ATTRIBUTES`
- direct flags such as `TREE_THIS_VOLATILE`, `TREE_READONLY`, `DECL_UNINLINABLE`, `DECL_WEAK`, `DECL_COMMON`, `DECL_PRESERVE_P`
- type variants or duplicate types via helpers like `build_variant_type_copy`, `build_duplicate_type`, `build_type_attribute_variant`, and `lang_hooks.types.reconstruct_complex_type`

Several handlers also canonicalize attribute arguments into internal forms, notably `handle_access_attribute`, which condenses access specifications into a string encoding for faster later use.

## Control Flow

1. Front-end attribute processing consults the tables in this file to resolve an attribute name to an `attribute_spec`.
2. Generic attribute application code calls the registered handler with the target node, attribute name, raw argument list, flags, and a `no_add_attrs` out-parameter.
3. Handlers typically:
   - verify the node kind (function, variable, type, field, etc.),
   - validate and sometimes rewrite arguments,
   - check conflicts with existing attributes or redeclarations,
   - mutate decl/type flags or rebuild types,
   - set `*no_add_attrs` when the attribute should be ignored or when the handler has already applied the effect manually.
4. Some handlers defer real semantics to later consumers and only validate attachment here. Examples include `hot`, `cold`, `flatten`, `gnu_inline`, and OpenMP-related attributes.
5. Query-side logic later uses `lookup_attribute`, direct tree flags, and `has_attribute(...)` to inspect whether an entity carries a given attribute.

Representative flows:

- `handle_section_attribute` validates target support, decl kind, string argument, local/TLS restrictions, redeclaration compatibility, asks the target hook `targetm.handle_generic_attribute(...)`, and then persists the section with `set_decl_section_name(...)`.
- `handle_copy_attribute` resolves the referenced symbol/type, rejects clearly nonsensical sources, copies admissible decl attributes through recursive `decl_attributes(...)` calls, and then copies type attributes as internal attributes.
- `handle_nonnull_attribute` and `handle_nonnull_if_nonzero_attribute` run each positional argument through `positional_argument(...)`, turning user-supplied indices into validated canonical values.
- `handle_access_attribute` either validates explicit `access(...)` syntax or merges internally synthesized access specs for arrays/VLAs into a condensed internal representation.

## Dependencies

This file depends heavily on GCC front-end and middle-end infrastructure through headers such as:

- `tree.h`, `tree-inline.h`, `tree-iterator.h`, `tree-pretty-print.h`
- `c-common.h`, `c-objc.h`, `langhooks.h`
- `attribs.h`
- `target.h`, `common/common-target.h`
- `diagnostic.h`, `gcc-rich-location.h`, `gcc-urlifier.h`
- `cgraph.h`
- `opts.h`, `gimplify.h`, `toplev.h`
- `ipa-strub.h`, `trans-mem.h`, `calls.h`, `stor-layout.h`

Key external integration hooks visible in the file:

- `targetm.attribute_takes_identifier_p`
- `targetm.handle_generic_attribute`
- `targetm.target_option.valid_attribute_p`
- `targetm.target_option.valid_version_attribute_p`
- `targetm.check_target_clone_version`
- `lang_hooks.types.reconstruct_complex_type`
- `decl_attributes(...)`

The file also depends on many shared GCC helpers for type construction, constant folding, diagnostic emission, and function signature introspection.

## Integration Points

### Parser/front-end integration

- The attribute tables are how C-family parsers learn which attributes are supported and how to dispatch them.
- `attribute_takes_identifier_p` influences parsing behavior for attribute arguments like `mode`, `format`, `cleanup`, `access`, and `counted_by`.
- Statement-only handling is explicitly split in places such as `handle_musttail_attribute`, which warns here because real handling lives in the parser.

### Target/back-end integration

- Target hooks gate features such as named sections and target-specific option attributes.
- `handle_section_attribute`, `handle_target_attribute`, `handle_target_version_attribute`, and `handle_target_clones_attribute` are direct bridges to target policy.
- `handle_optimize_attribute` temporarily rewrites optimization/target option state and propagates effects to cgraph nodes if already materialized.

### Symbol/type system integration

- Many handlers mutate direct tree flags used elsewhere in GCC instead of or in addition to storing a list attribute. Examples: `TREE_THIS_VOLATILE` for `noreturn`, `TREE_READONLY` for `const`, `DECL_UNINLINABLE` for `noinline`/multi-version clone cases, and `DECL_COMMON` for `common`/`nocommon`.
- `handle_copy_attribute` is a broad integration point because it replays copied attributes back through `decl_attributes(...)`, allowing downstream handlers to revalidate or normalize them for the new target declaration/type.
- `has_attribute(...)` provides attribute introspection for builtins and compile-time queries, including special-case support for attributes represented only by node flags.

### Language-specific integration

- Objective-C-specific handlers exist for `NSObject`, `objc_root_class`, and `objc_nullability`.
- C-only behavior appears in `handle_hardbool_attribute`.
- C++-specific behavior appears in conflict handling and type-position logic, such as `maybe_adjust_arg_pos_for_attribute(...)` and class-type handling for `hot`/`cold`.

## Risks

- The file mixes two representations of attributes: explicit attribute list nodes and direct tree flags. That creates consistency risk for code that assumes one representation only. The `noreturn`, `const`, `deprecated`, `aligned`, and `vector_size` cases in `has_attribute(...)` show how much special handling is needed.
- Redeclaration merging is subtle. `validate_attr_args(...)`, `append_access_attr(...)`, and `handle_copy_attribute(...)` all have to reconcile prior declarations, internal synthesized forms, and explicit source attributes without producing contradictory metadata.
- `handle_copy_attribute` intentionally skips linkage/visibility/inlining-sensitive attributes, but it still propagates a wide set of others through recursive `decl_attributes(...)` calls. That makes it a high-risk path for accidental behavior changes when new attributes are added.
- `handle_access_attribute` uses an internal string encoding for condensed access specs. That is efficient, but it is fragile: correctness depends on every producer/consumer agreeing on the encoding and merge semantics.
- Several handlers deliberately defer semantic meaning to later code (`hot`, `cold`, OpenMP attributes, `flatten`, `gnu_inline`). Misunderstanding this file alone can lead to false assumptions that validation here is the complete implementation.
- `handle_optimize_attribute` temporarily mutates global option state to build function-specific nodes. That is sensitive to ordering and error handling, and the code already contains checking-mode compensation for inconsistent global state.

## Test/Build Signals

- The file contains many explicit diagnostics (`warning`, `warning_at`, `pedwarn`, `error`, `error_at`, `inform`) and therefore likely has broad testsuite coverage for both acceptance and rejection cases rather than only code generation outcomes.
- There are internal assertions and invariants such as `gcc_assert(...)`, `gcc_checking_assert(...)`, and `gcc_unreachable()`, indicating checking builds are expected to exercise invalid-state detection.
- Feature gating is visible through compile-time/runtime flags and target capability checks:
  - `flag_gimple` for `signed_bool_precision`
  - `flag_cf_protection` for `nocf_check`
  - `flag_strub` for `strub`
  - target hooks for named sections and target-version/clone validation
- The presence of normalization helpers (`positional_argument`, `validate_attr_args`, `append_access_attr`) suggests tests should cover:
  - prototype vs non-prototype functions,
  - redeclarations with matching and conflicting attribute arguments,
  - type-vs-decl placement,
  - interactions with target-specific restrictions,
  - `__builtin_has_attribute` queries for both list-backed and flag-backed attributes.

## File-Level Summary

`c-attribs.cc` is the central C-family attribute normalization layer in GCC. Its main responsibilities are registering common attributes, rejecting invalid uses early, converting user-facing arguments into canonical internal forms, and encoding attribute meaning either in attribute lists or directly on tree nodes. The most consequential logic is not the large number of simple one-off handlers, but the shared validation and merge machinery that keeps redeclarations, copied attributes, parameter-position attributes, and target-specific options coherent across the front end.
