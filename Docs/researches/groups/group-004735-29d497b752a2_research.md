## `sources/libabigail/src/abg-config.cc`
Purpose: defines `abigail::config` defaults and exposes library/ABIXML version query functions.

- `config::config()` seeds serialization-related defaults from compile-time macros in `abg-version.h`: ABIXML major/minor, XML indent `2`, translation-unit suffixes `.bi` and `.abi`.
- API surface is small and stateful: getters/setters for format versions, XML indent, and TU/archive suffixes.
- `abigail_get_library_version(...)` and `abigail_get_abixml_version(...)` expose version metadata via exported C-linkage functions, but use `std::string&` parameters, so this is C ABI naming rather than C ABI compatibility.
- Dependencies are limited to internal/export macros plus version/config headers.
- Integration role: this is the central runtime source for format/version defaults later consumed by corpus initialization.
- Risks: no validation on setters; callers can install arbitrary version strings or indentation values. The `extern "C"` functions are only callable from C++ despite C linkage.
- Study notes: pair this with `abg-config.h`/`abg-version.h` to see how compile-time version macros feed runtime corpus serialization.

## `sources/libabigail/src/abg-corpus-priv.h`
Purpose: private storage and helper logic for corpus export filtering, symbol-ID indexing, and type/scope lookup maintenance.

- Main private type is `corpus::exported_decls_builder::priv`, which owns:
  - references to exported function/variable vectors,
  - lazily compiled suppress/keep regex lists,
  - ID-to-function / ID-to-variable maps keyed by `interned_string`,
  - symbol-ID allowlists.
- Export inclusion rules are explicit and layered:
  - symbol must be public,
  - pass symbol-ID keep filtering,
  - not match suppress regex,
  - match keep regex when keep lists are non-empty.
- Duplicate handling is deliberate:
  - functions are deduped by ID plus qualified name, with an alternate path using pretty representation for alias collisions,
  - variables are deduped by ID plus qualified name.
- `corpus::priv` stores the broader corpus state: format versions, `environment`, group membership, regex/symbol filters, path/soname/architecture, translation units, exported/undefined decl collections, symbol-table handle, type maps, and multiple lazily built symbol caches.
- Dependencies: IR types from `abg-ir.h`, interned strings, regex compilation/matching, smart-pointer utilities, and symbol-table abstractions.
- Integration role: this header is the hidden policy/mechanics layer used by `abg-corpus.cc` to build exported ABI surfaces and by readers to populate corpora.
- Risks:
  - In `add_fn_to_id_fns_map` and `add_var_to_id_vars_map`, alias processing computes `sym_id` but indexes/inserts with `fn_id`/`var_id` again; alias IDs appear not to be recorded under their own keys.
  - Compiled regex caches are only populated once; mutating the underlying string lists afterward leaves stale compiled filters.
  - Many caches are mutable and lazily built, so thread-safety is not evident.
- Study notes: the most important paths are `keep_wrt_*` filtering helpers and the ID maps, because later lookup/reporting behavior depends on them.

## `sources/libabigail/src/abg-corpus.cc`
Purpose: implements corpus and corpus-group behavior: exported decl collection, symbol-table views, reachability bookkeeping, and group aggregation.

- `corpus::exported_decls_builder` is the public wrapper around the private builder in `abg-corpus-priv.h`. Its key entry points are:
  - `maybe_add_fn_to_exported_fns`
  - `maybe_add_var_to_exported_vars`
  - `fn_id_maps_to_several_fns`
- `corpus::priv` lazy-builds multiple symbol-derived caches from `symtab_`:
  - sorted defined/undefined function and variable symbols,
  - name-to-symbol multimaps,
  - unreferenced symbols not attached to exported decls.
- Corpus object responsibilities visible here:
  - translation unit membership and lookup by absolute path,
  - format version init from `environment::get_config()`,
  - path/needed/soname/architecture metadata,
  - exported vs undefined function/variable collections,
  - reachable vs non-reachable public-interface types,
  - regex and symbol-ID keep/suppress controls,
  - sorting and lookup of exported decls.
- `maybe_drop_some_exported_decls()` reapplies the same keep/suppress policy after initial build, acting as a cleanup pass on already collected exports.
- `corpus_group` aggregates multiple corpora, deduping functions/variables by interned ID and merging symbol maps / unreferenced symbols / public type reachability state.
- Dependencies: `abg-reader.h`, `abg-writer.h`, `abg-symtab-reader.h`, tools utils, IR private helpers, regex-based filtering via the builder, and ELF symbol abstractions.
- Integration role: this is the hub object that readers populate and diff/report code later consumes. Most higher-level ABI operations flow through this implementation.
- Risks:
  - `corpus_group::get_sorted_fun_symbols()` and `get_sorted_var_symbols()` use `j != ...begin()` instead of `j != ...end()`, so their inner loops never execute; sorted group symbol lists stay empty.
  - Lazy caches are not invalidated when `symtab_`, exported decls, or keep/suppress lists change after first access.
  - `lookup_variables()` assumes `get_exported_decls_builder()` is usable; it dereferences builder-private maps directly.
  - `operator==` compares translation units in sequence only; other corpus metadata and symbols are ignored here.
- Study notes: trace `readers -> exported_decls_builder -> corpus::{sort,lookup,get_unreferenced_*}` to understand how raw symbol/debug info becomes the ABI surface.

## `sources/libabigail/src/abg-ctf-reader.cc`
Purpose: reads ELF-contained CTF debug information and builds libabigail IR/corpus objects from it.

- Core abstraction is `ctf::reader`, derived from `elf_based_reader`.
  - Tracks a `ctf_archive_t*`, raw CTF/symtab/strtab section buffers, current translation unit, a CTF-type-to-IR cache, and a set of unknown CTF type IDs.
  - Defers canonicalization until all types are built via `canonicalize_all_types()`.
- Entry flow in `read_corpus(...)`:
  1. mark origin with `corpus::CTF_ORIGIN`,
  2. `slurp_elf_info(status)` to read ELF symbols and required sections,
  3. open CTF archive from kernel `vmlinux.ctfa` or in-file sections,
  4. `process_ctf_archive()` to iterate public symbols and attach function/variable decls,
  5. canonicalize types and sort corpus exports.
- Important type builders:
  - `process_ctf_base_type`
  - `process_ctf_typedef`
  - `process_ctf_function_type`
  - `process_ctf_struct_type`
  - `process_ctf_union_type`
  - `process_ctf_array_type`
  - `process_ctf_qualified_type`
  - `process_ctf_pointer_type`
  - `process_ctf_enum_type`
  - `process_ctf_forward_type`
- Important configuration/behavior points:
  - one synthetic translation unit is created for all CTF content, with language forced to `LANG_C`;
  - public ELF symbols drive what gets materialized;
  - kernel mode has special fallback to locate `vmlinux.ctfa`;
  - named types may be reused from a corpus group via `should_reuse_type_from_corpus_group()`.
- Dependencies: libctf API, ELF helpers, symbol-table reader, IR/private IR utilities, exported-decls builder, and tooling helpers for filesystem lookup/timing.
- Integration role: one frontend/backend reader implementation that populates a corpus from CTF instead of DWARF or ABIXML.
- Risks:
  - several failures are handled by silent skip/ignore, so type coverage can degrade without hard failure;
  - diagnostics are mixed between status flags and raw `fprintf/cerr`;
  - `reset()` clears only part of reader state; `types_map`, `unknown_types_set`, and section buffers are not cleared here in the visible code;
  - qualification stripping mutates array element qualification before canonicalization and assumes non-canonical types.
- Study notes: the key design pattern is “build/cache incomplete IR first, then canonicalize later” to handle recursive C types and cross-references safely.

## `sources/libabigail/src/abg-default-reporter.cc`
Purpose: implements the default textual ABI-diff reporter for corpora, types, functions, variables, and symbols.

- Central policy method: `default_reporter::diff_has_net_changes(const corpus_diff*)` decides whether a corpus diff contains unsuppressed changes worth treating as net ABI changes.
- The file is organized as many overloads of `report(...)` for diff node types such as:
  - `type_decl_diff`, `enum_diff`, `typedef_diff`,
  - `qualified_type_diff`, `pointer_diff`, `reference_diff`,
  - `function_type_diff`, `function_decl_diff`, `var_diff`,
  - `class_diff`, `union_diff`, `scope_diff`,
  - `translation_unit_diff`, `corpus_diff`.
- Reporting behavior depends heavily on diff metadata and context:
  - `to_be_reported()`
  - suppression/filtering state
  - allowed categories like `TYPE_DECL_ONLY_DEF_CHANGE_CATEGORY`, `ACCESS_CHANGE_CATEGORY`, `NON_VIRT_MEM_FUN_CHANGE_CATEGORY`
  - presentation toggles such as stats-only, leaf-only, symbol/linkage display.
- Dependencies: comparison internals/private reporter helpers, diff context/filtering utilities, IR pretty-printers, symbol alias reporting, and vtable/member introspection helpers.
- Integration role: final human-facing serialization layer over the diff graph produced elsewhere; it turns structural diff objects into ABI review output.
- Risks:
  - correctness depends on many helper predicates/macros outside this file; the code is report-policy-heavy and easy to desynchronize from diff categorization.
  - Re-entrancy/duplication control relies on “being reported / reported once” bookkeeping macros; subtle cycles or missed flags would affect output stability.
  - Output formatting is complex and branchy, so suppressed vs redundant vs leaf-only interactions are a likely maintenance hotspot.
- Study notes: start with `report(const corpus_diff&)`, then drill into `function_decl_diff`, `var_diff`, and `class_diff`; those paths cover most user-visible ABI reports.

## `sources/libabigail/src/abg-diff-utils.cc`
Purpose: small utility implementation layer for edit-graph/LCS/SES operations used by diffing code.

- Visible helpers wrap generic diff machinery for string inputs:
  - `ends_of_furthest_d_paths_overlap`
  - `point_is_valid_in_graph`
  - `snake_end_points`
  - `compute_middle_snake`
  - `ses_len`
  - `compute_lcs`
  - `compute_ses`
- The implementation explicitly references Myers-style terminology: edit graph, furthest forward/reverse `d`-paths, snake, shortest edit script, longest common subsequence.
- Dependencies are minimal here: `abg-diff-utils.h`, internal support types like `point`, `snake`, `d_path_vec`, `edit_script`, and generic template algorithms declared elsewhere.
- Integration role: adapter layer that exposes convenient char-string versions of the generic diff algorithms used by higher-level ABI diff code.
- Risks:
  - uses `strlen`, so inputs must be NUL-terminated C strings and cannot handle embedded NUL bytes;
  - casts sizes to `int`, which is fine for ordinary strings but not ideal for very large inputs;
  - this file mostly delegates to templates elsewhere, so behavior-critical logic is not local.
- Study notes: this file is best read as API glue; the real algorithmic detail likely lives in `abg-diff-utils.h` templates and associated data structures.
