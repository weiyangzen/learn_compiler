# Research: sources/gcc/gcc/ipa-free-lang-data.cc

## Purpose

`ipa-free-lang-data.cc` strips language-front-end-specific tree data from GCC IL before it proceeds through middle-end/LTO stages. Its goal is not generic dead-data cleanup; it specifically rewrites or clears front-end structures that are hard to stream, irrelevant after parsing, or dangerous for later interprocedural merging and ODR checks.

## Important APIs and Data Structures

- `free_lang_data_d`: work state for the pass, containing:
  - `worklist` to avoid deep recursion,
  - `pset` to deduplicate visited trees,
  - `decls` and `types` vectors collected for later cleanup.
- Discovery helpers:
  - `find_decls_types(...)`
  - `find_decls_types_r(...)`
  - `find_decls_types_in_node(...)`
  - `find_decls_types_in_var(...)`
  - `find_decls_types_in_asm(...)`
  - `find_decls_types_in_eh_region(...)`
- Type simplification helpers:
  - `fld_simplified_type_name(...)`
  - `fld_type_variant_equal_p(...)`
  - `fld_type_variant(...)`
  - `fld_incomplete_type_of(...)`
  - `fld_simplified_type(...)`
  - caches `fld_incomplete_types` and `fld_simplified_types`
- Cleanup routines:
  - `free_lang_data_in_one_sizepos(...)`
  - `free_lang_data_in_binfo(...)`
  - `free_lang_data_in_type(...)`
  - `free_lang_data_in_decl(...)`
  - `free_lang_data_in_cgraph(...)`
  - top-level `free_lang_data()`
- Pass registration:
  - `pass_ipa_free_lang_data`
  - `make_pass_ipa_free_lang_data(...)`

## Control Flow

The pass entry point is `free_lang_data()`. It first short-circuits for LTO frontend mode or for compilations not generating LTO/offload output, except that it still rebuilds the type inheritance graph for consistency.

When active, the pass:

1. Initializes simplified/incomplete-type caches.
2. Ensures a translation unit decl exists.
3. Assigns alias sets to standard integer types while their front-end layout is still intact.
4. Calls `free_lang_data_in_cgraph(&fld)`.

`free_lang_data_in_cgraph` performs the pass in three stages:

1. Traverse all functions, alias pairs, variables, and asm nodes to discover every reachable `DECL` and `TYPE`.
2. Force assembler names on all collected declarations before mangling-relevant language data is destroyed.
3. Clean declarations first, then types.

Discovery is deliberately broader than ordinary referenced-variable scans. `find_decls_types_r` walks trees, but also manually follows fields that `walk_tree` would miss, such as declaration attributes, function arguments, field offsets, BINFO links, TYPE variants, local blocks, constructor indices, EH region type lists, and asm `TREE_PURPOSE` nodes.

Cleanup logic is specialized by node kind:

- `free_lang_data_in_decl` clears language flags, normalizes visibility/addressability, drops saved GENERIC trees, detaches FE-only contexts, fixes up function arguments for retained GIMPLE bodies, and strips builtins from translation-unit blocks.
- `free_lang_data_in_type` clears language flags, simplifies function/method signatures, prunes non-field aggregate members, rewrites BINFO, normalizes enum metadata, resets self-referential sizes/positions, and collapses type names/contexts into stream-safe forms.
- `free_lang_data_in_one_sizepos` replaces placeholder-containing size/position expressions with dummy `PLACEHOLDER_EXPR`s so later gimplification/streaming does not see FE-only call expressions.

After tree cleanup, `free_lang_data()` resets a set of `lang_hooks`, optionally verifies cleaned types in checking builds, resets diagnostic defaults, rebuilds the type inheritance graph, and deletes the temporary caches.

## Dependencies

This file sits at the boundary between front-end trees and middle-end IL:

- Tree/GIMPLE/callgraph infrastructure: `tree.h`, `gimple.h`, `cgraph.h`
- Front-end hooks and defaults: `langhooks.h`, `langhooks-def.h`
- Diagnostics and exception metadata: `tree-diagnostic.h`, `diagnostic.h`, `except.h`
- Alias and attribute handling: `alias.h`, `attribs.h`
- IPA support: `ipa-utils.h`

It also depends on numerous global tree conventions such as `TYPE_BINFO`, `DECL_SAVED_TREE`, EH region layout, builtin tables, translation-unit blocks, and type canonicalization rules.

## Integration Points

- LTO/offload pipelines rely on this pass to make IL stream-safe and reduce FE-specific state before serialization.
- Type merging, ODR checking, devirtualization, and alias analysis all depend on the exact subset of information preserved here.
- `lang_hooks.free_lang_data` lets each front end participate before the generic cleanup runs.
- `assign_assembler_name_if_needed(...)` is intentionally sequenced before decl/type cleanup so mangling still has enough information.
- `rebuild_type_inheritance_graph()` is run both on the fast path and full path, indicating later profile/devirtualization logic expects consistent inheritance metadata.

## Risks

- The pass performs destructive normalization on shared tree nodes. If discovery misses a reachable type/decl, later consumers may observe half-cleaned or inconsistent structures.
- Type simplification is intentionally selective. Over-aggressive simplification could break devirtualization, alias sets, or debug/type-merging behavior; under-simplification leaves unstreamable FE artifacts behind.
- Ordering matters: decls are cleaned before types because assembler-name generation may still need type information. Reordering would risk mangling failures.
- The file contains known compromise points, including disabled array-type simplification and comments referencing historical PRs. That signals areas where correctness is delicate.
- Context stripping for virtual methods/tables and destructors is intentionally conservative. Missing one of those exceptions can break alias walking or devirtualization across units.

## Test/Build Signals

- The pass is registered as `"*free_lang_data"` with `TV_IPA_FREE_LANG_DATA`, which is the pipeline anchor for pass-order regressions.
- In checking builds, cleaned types are revalidated with `verify_type(t)`, making bootstrap/checking configurations a direct signal path for regressions.
- Several comments mention LTO streaming and specific historical bugs, indicating that cross-TU and streaming tests are the most meaningful validation surface.
- The code resets diagnostics and lang hooks explicitly after cleanup; failures appearing later in the pipeline may still originate here if front-end callbacks survive longer than expected.
