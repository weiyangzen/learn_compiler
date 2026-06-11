## `sources/libabigail/src/abg-comparison.cc`

Visible chunk implements much of libabigail’s ABI diff engine in `abigail::comparison`. It defines the core diff graph model, canonical diff caching, traversal, filtering/suppression, category handling, and many concrete diff node implementations for ABI IR objects.

**Purpose and role:**  
This file compares libabigail IR entities and builds a graph of `diff` nodes representing ABI changes. The graph is later traversed, filtered, categorized, and reported through reporter objects. The visible code is central ABI-comparison infrastructure, not just formatting.

**Important symbols and configuration:**

- `diff_context`: owns comparison state: canonical diff cache, live diff retention, visited-node tracking, filters, suppressions, category policy, reporting flags, output streams, and corpus links.
- `diff`: base graph node with first/second subjects, parent/children links, canonical diff pointer, traversal state, category state, suppression/filter checks, and reporter dispatch.
- `type_diff_base` / `decl_diff_base`: base classes for type and declaration diffs.
- Concrete visible diff nodes include `distinct_diff`, `var_diff`, `pointer_diff`, `reference_diff`, `ptr_to_mbr_diff`, `qualified_type_diff`, `subrange_diff`, `array_diff`, `enum_diff`, `class_or_union_diff`, `class_diff`, `base_diff`, `union_diff`, `scope_diff`, `fn_parm_diff`, `function_type_diff`, `function_decl_diff`, `type_decl_diff`, `typedef_diff`, and the start of `translation_unit_diff`.
- `compute_diff(...)` overloads dispatch by IR kind and create canonicalized diff nodes.
- `try_to_diff<T>` handles type-specific dispatch; `class_decl` has a specialization that resolves declaration-only classes to definitions when possible.
- `diff_category` bit operators and helpers define harmless/harmful category sets and stream serialization.
- Sorting helpers normalize report order for enumerators, variables, functions, data members, ELF symbols, base specs, parameter diffs, and general diff maps.

**Dependencies:**  
The file depends heavily on libabigail private/internal headers:

- `abg-comparison-priv.h` for private data structures and diff declarations.
- `abg-reporter-priv.h` for `default_reporter`, `leaf_reporter`, and report dispatch.
- `abg-tools-utils.h` for logging timers.
- IR types and helpers visible by use: `decl_base`, `type_base`, `class_decl`, `union_decl`, `enum_type_decl`, `function_decl`, `var_decl`, `elf_symbol`, `translation_unit`, `corpus`, `equals`, `is_type`, `is_decl`, `is_var_decl`, `is_function_decl`, etc.
- Uses `edit_script`, `deletion`, and `insertion` to convert low-level sequence diffs into higher-level added/deleted/changed lookup tables.

**Integration behavior:**  
Diff construction usually computes child diffs first, then creates the node and calls `ctxt->initialize_canonical_diff(...)`. Child graph links are added lazily through `finish_diff_type()` and `chain_into_hierarchy()`. Children are stored as raw `diff*`, while ownership/lifetime is retained by `diff_context::keep_diff_alive`, avoiding reference cycles.

Filtering flows through `diff_context::maybe_apply_filters`, which applies registered filters and propagates categories. Reporting is delegated to `context()->get_reporter()->report(...)`, with reporter type selected by `show_leaf_changes_only()` unless explicitly set.

**ABI-specific logic:**  
The code considers C++ ABI details such as virtual member functions, base layout, anonymous data members, vtable-relevant virtual destructors, ELF symbol presence, linkage names, and symbols unreferenced by debug info. Class and union diffs build lookup tables for data member changes, base changes, virtual member function changes, and anonymous-data-member replacement patterns.

**Risks and sharp edges visible in this chunk:**

- `is_diff_of_global_decls` assigns both `first` and `second` from `d->first_subject()`, which looks suspicious in the visible code.
- `array_diff::compute_diff` compares `first->get_subranges().size()` to itself, likely intended to compare first vs. second.
- Several places rely on `ABG_ASSERT`; release behavior depends on assert configuration.
- `diff_context::add_suppressions` does not clear direct/negated suppression caches, unlike `suppressions()` and `add_suppression`.
- Canonical diff and shared `priv_` optimizations reduce memory but make object lifetime and mutation discipline important.
- `SKIP_MEM_FN_IF_VIRTUALITY_DISALLOWED` uses `allowed_category | CATEGORY` in conditions; bitwise OR there may be questionable if the intent is membership testing.

**Study notes:**  
Read this file as a graph builder plus policy engine. The key mental model is: `compute_diff` creates typed nodes, `diff_context` canonicalizes and owns state, `chain_into_hierarchy` exposes typed child relationships as generic graph edges, filters assign categories, and reporters serialize the resulting graph. The visible chunk is partial; later parts likely complete translation-unit and corpus-level comparison/reporting.
