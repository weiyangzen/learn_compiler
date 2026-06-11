## `sources/libabigail/src/abg-comparison.cc`

**Purpose:** This chunk implements major ABI comparison machinery for libabigail: translation unit diffs, corpus-level diffs, diff statistics, suppression/filter application, leaf-change collection, redundancy/category propagation, diff traversal/printing, and helper predicates for recognizing specific diff shapes.

**Important symbols/configuration:**
- `compute_diff(translation_unit_sptr, ...)` builds a `translation_unit_diff`, compares global scopes, and initializes canonical diff state.
- `diff_maps` stores leaf diff nodes by kind: basic type, enum, class, union, typedef, array, reference, function type/decl, var decl, distinct, and function parameter diffs. It also maps diff nodes to impacted public interfaces.
- `corpus_diff::diff_stats` tracks added/removed/changed functions, variables, unreferenced ELF symbols, leaf changes, incompatible changes, and unreachable type changes, with “filtered out” and “net” variants.
- `corpus_diff::priv::compare_fns_vars_and_ensure_lookup_tables_populated()` classifies functions/variables as added, deleted, or changed using hash maps keyed by function ID or variable ID.
- `compute_unreferenced_symbol_set_diff()` performs hash-based added/deleted detection for unreferenced ELF function/variable symbols.
- `apply_suppressions`, `suppression_categorization_visitor`, `category_propagation_visitor`, and `redundancy_marking_visitor` implement reporting categorization.
- `leaf_diff_node_marker_visitor` collects local, reportable leaf changes when `show_leaf_changes_only()` is enabled.
- `diff_node_visitor` provides the base traversal interface with overloads for each diff node type.

**Dependencies visible in the chunk:**
- ABI IR types: `corpus`, `translation_unit`, `scope_decl`, `function_decl`, `var_decl`, `type_base`, `elf_symbol`.
- Diff node types: `diff`, `scope_diff`, `corpus_diff`, `function_decl_diff`, `var_diff`, `enum_diff`, `class_diff`, `typedef_diff`, etc.
- Context/reporting/filtering: `diff_context`, `filtering::*`, suppressions, reporters, category bitmaps.
- STL containers and utilities: `unordered_map`, `vector`, maps, sets, smart pointers, streams.
- ABI-specific utility functions: pretty representations, symbol lookup, sorting maps, `compute_diff`, `diff_utils::compute_diff`.

**Integration role:** `corpus_diff` is the central object connecting raw ABI corpora to user-facing reports. It computes lookup tables, applies suppressions and filters, marks leaf diffs, calculates summary statistics, answers compatibility queries, and delegates final rendering to the configured reporter.

**Risks and edge cases:**
- Hash-based function diffing overwrites duplicate function IDs; variable handling explicitly tolerates duplicate static member variables, but function duplicates are not similarly guarded in this chunk.
- Several net counters subtract filtered counts and rely on `ABG_ASSERT` for invariants; bad suppression accounting can underflow in non-asserting builds.
- Filtering changes semantics: hidden context flags like `show_deleted_fns`, `show_added_vars`, `show_symbols_unreferenced_by_debug_info`, and `show_leaf_changes_only` directly affect reported stats.
- Unreferenced symbol handling has special logic for default-versioned symbols versus unversioned symbols; versioning mistakes could misclassify additions.
- Redundancy marking is subtle and stateful through `diff_context` visited-node tracking; traversal policy changes must preserve visited-state restoration.
- Leaf-diff collection intentionally excludes many local changes, including pointer/reference/typedef/array/parameter-only diffs, anonymous type diffs, declaration-only changes, and some name changes.

**Study notes:**
- Read this chunk around three passes: diff construction, suppression/filter categorization, then reporting/statistics.
- The hash-based comparison comments are important: this code avoids previous quadratic Myers-diff behavior for large corpora.
- Compatibility is not just “has changes”; `has_incompatible_changes()` combines soname/architecture changes, removals, harmful function/variable changes, unreferenced symbol removals, and harmful unreachable type changes after filters/suppressions run.
- Traversal depends on canonical diff equivalence classes; category propagation often updates both the current node and its canonical representative.
