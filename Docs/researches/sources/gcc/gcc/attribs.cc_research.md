# Research: sources/gcc/gcc/attribs.cc

## Purpose
`attribs.cc` is GCC's central implementation file for declaration and type attribute handling. It initializes the attribute registry from language hooks, target hooks, plugins, and ignored-attribute options; applies attributes to declarations and types; merges and compares attribute sets; supports function multiversioning helpers; and emits diagnostics for invalid, conflicting, or missing attributes.

## Important APIs/data structures
- `attribute_tables`, `attributes_table`, `scoped_attributes`, and `attribute_hasher` implement the namespace-aware attribute registry. `init_attributes()` populates these tables from `lang_hooks.attribute_table`, `targetm.attribute_table`, ignored-attribute CLI entries, and `PLUGIN_ATTRIBUTES` callbacks.
- `decl_attributes(tree *node, tree attributes, int flags, tree last_decl)` is the main application entry point. It resolves attribute specs, checks arity and applicability, invokes per-attribute handlers, updates `DECL_ATTRIBUTES` or `TYPE_ATTRIBUTES`, and may return deferred attributes for later processing.
- Lookup helpers include `lookup_attribute_spec()`, `lookup_scoped_attribute_spec()`, `private_lookup_attribute(...)`, `get_attribute_name()`, `get_attribute_namespace()`, and `cxx11_attribute_p()`. Together they normalize GNU and C++11 scoped attributes into a common access model.
- Attribute equivalence and set operations are handled by `attribute_value_equal()`, `simple_cst_list_equal()`, `attribute_list_equal()`, `attribute_list_contained()`, `merge_attributes()`, `remove_attribute()`, `duplicate_one_attribute()`, `merge_type_attributes()`, and `merge_decl_attributes()`.
- Type-sensitive helpers include `build_type_attribute_variant()`, `build_type_attribute_qual_variant()`, `comp_type_attributes()`, `affects_type_identity_attributes()`, and `restrict_type_identity_attributes_to()`. These decide whether attributes alter canonical type identity and whether structural equality is required.
- Platform- and feature-specific support includes `handle_dll_attribute()` / `merge_dllimport_decl_attributes()` for Windows-style import/export semantics, `sorted_attr_string()`, `make_dispatcher_decl()`, `is_function_default_version()`, and `functions_b_resolvable_from_a()` for function multiversioning, plus `init_attr_rdwr_indices()` / `get_parm_access()` and `attr_access` methods for parsing `access` attributes.

## Control flow
- Startup flows through `init_attributes()`: it guards on `attributes_initialized`, records language and target attribute tables, optionally runs `check_attribute_tables()` under `flag_checking`, registers every scoped attribute, processes `-Wno-attributes=...` via `handle_ignored_attributes_option()`, then invokes plugin callbacks.
- Attribute application flows through `decl_attributes()`. Before iterating, it injects pragma-derived `optimize` and `target` attributes, expands implied attributes such as `naked -> noipa` and `noipa -> noinline/noclone/no_icf`, and lets `targetm.insert_attributes()` add target-specific entries.
- For each attribute, `decl_attributes()` resolves the spec, rejects unknown or malformed uses, redirects type-required or function-type-required attributes to the appropriate node, checks exclusion rules with `diag_attr_exclusions()`, invokes any custom handler, relayouts affected decls, and either mutates the attribute list in place or builds a distinct type variant.
- Type-compatibility checks in `comp_type_attributes()` first compare only specs marked `affects_type_identity`, then apply special cases such as `transaction_safe` and `nocf_check`, then defer final target policy to `targetm.comp_type_attributes()`. This result feeds canonical-type construction in `build_type_attribute_qual_variant()`.
- Merge and comparison helpers operate mostly on attribute lists, using name lookup plus `attribute_value_equal()` to avoid duplicate entries while preserving cases with unique-valued attributes and reverse declaration ordering.
- Alias diagnostics flow through `decls_mismatched_attributes()` and `maybe_diag_alias_attributes()`, which compare declarations against a blacklist/whitelist of optimization-relevant attributes and emit warnings for aliases that are more or less restrictive than their targets.

## Dependencies
- Core GCC tree infrastructure: `tree.h`, `coretypes.h`, `stringpool.h`, `stor-layout.h`, `fold-const.h`.
- Diagnostics and printing: `diagnostic-core.h`, `diagnostic.h`, `pretty-print.h`, `pretty-print-markup.h`, `tree-pretty-print.h`, `intl.h`, `gcc-urlifier.h`.
- Target and language hooks: `target.h`, `langhooks.h`, `plugin.h`, `cgraph.h`.
- Specialized subsystems: `ipa-strub.h` for `strub` compatibility checks, and OpenMP/tree clause support through attribute-value comparisons on `OMP_CLAUSE` nodes.
- Memory/container utilities: `hash-set.h`, GCC `vec`, `hash_table`, and allocation helpers such as `XNEWVEC`.

## Integration points
- Front ends and middle-end callers use declarations from `attribs.h`, especially `decl_attributes()`, lookup helpers, merge helpers, and type-variant builders.
- Language and target backends register attribute specs through `lang_hooks.attribute_table`, `targetm.attribute_table`, `register_scoped_attributes()`, `register_attribute()`, and plugin `PLUGIN_ATTRIBUTES` hooks.
- Target-specific behavior is delegated through hooks such as `targetm.insert_attributes()`, `targetm.comp_type_attributes()`, `targetm.valid_dllimport_attribute_p()`, and function multiversioning name mangling.
- Call graph integration appears in `make_dispatcher_decl()`, which creates dispatcher decls and wires them into `cgraph_node` / `cgraph_function_version_info`.
- The `attr_access` helpers integrate declaration attributes with later analysis passes that need positional read/write/size metadata for function parameters.

## Risks
- `decl_attributes()` is a high-fan-in routine with many flag-controlled paths. Incorrect flag combinations or handler behavior can silently redirect attributes to declarations versus types, defer them unexpectedly, or drop them with only warnings.
- Type-identity handling is subtle. `build_type_attribute_qual_variant()` and `comp_type_attributes()` influence canonical types and structural equality, so mistakes can produce latent ABI, aliasing, or type-merging bugs.
- The ignored-attribute mechanism allocates synthetic `attribute_spec` records with `max_length == -2`; lifecycle depends on `free_attr_data()`. Missing cleanup or duplicate registration could leak memory or trip hash assertions.
- Windows import/export logic rewrites linkage, visibility, and extern/static state. Regressions here can change symbol emission or produce link-time failures.
- `merge_attributes()` preserves order-dependent semantics for unique-valued attributes. Any change in merge ordering can alter later diagnostics or optimization decisions.

## Test/build signals
- `#if CHECKING_P` selftests define `selftest::attribs_cc_tests()` and `test_attribute_exclusions()`, verifying that encoded attribute exclusion relations are symmetric.
- Heavy use of `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` shows the file relies on checking builds to validate namespace registration, spec invariants, and internal tree-shape assumptions.
- The file includes generated GC support via `#include "gt-attribs.h"`, signaling participation in GCC's GTY/gengtype build pipeline.
- Diagnostic paths are dense: warnings for ignored, conflicting, or mismatched attributes and hard errors for malformed arguments or illegal `dllimport` uses provide strong runtime signals during compiler bootstrap and testsuite runs.
