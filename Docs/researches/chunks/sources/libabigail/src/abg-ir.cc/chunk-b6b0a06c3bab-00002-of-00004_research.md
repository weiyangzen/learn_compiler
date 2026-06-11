## `sources/libabigail/src/abg-ir.cc`

This chunk implements core libabigail IR utilities for type naming, pretty/debug representations, type classification, lookup, synthesis, canonicalization, and base type behavior. It is central ABI infrastructure: most higher-level comparison, corpus lookup, DWARF/XML ingestion, and emission paths likely depend on these functions to identify and normalize IR nodes.

Important symbols include `get_type_name`, `get_function_type_name`, `get_method_type_name`, `get_pretty_representation`, `get_class_or_union_flat_representation`, `get_enum_flat_representation`, `get_debug_representation`, `types_are_compatible`, `classes_have_same_layout`, many `is_*` runtime type predicates, lookup helpers such as `lookup_type`, `lookup_class_type`, `lookup_function_type`, and mutation helpers `maybe_update_types_lookup_map`. Canonicalization is handled by `type_base::get_canonical_type_for`, `canonicalize`, `compare_canonical_type_against_candidate`, `candidate_matches_a_canonical_type_hash`, and `maybe_adjust_canonical_type`.

The naming logic distinguishes user-facing names from internal names. Internal names normalize anonymous types by kind and normalize “real” integral type spelling so ABI-equivalent forms such as `long int` and `long long int` can share canonicalization behavior when sizes match. Qualified, pointer, reference, function, and method names are constructed from underlying type names and interned through `environment`.

Dependencies are mostly internal IR services: `environment`, `corpus`, `translation_unit`, `type_maps`, `scope_decl`, `decl_base`, `type_base`, class/union/enum/function type nodes, `location`, `interned_string`, hash/canonical-type helpers, and traversal visitors. External ABI tooling relevance appears in `abi::__cxa_demangle`, ELF symbol handling in `maybe_adjust_canonical_type`, corpus origin checks such as `ELF_ORIGIN`, `NATIVE_XML_ORIGIN`, and `LINUX_KERNEL_BINARY_ORIGIN`, plus hash/index reuse for ABIXML canonicalization.

Lookup is map-first where possible. Translation units and corpora maintain per-kind maps keyed by interned qualified names, with slower scope walking fallback helpers. `lookup_type_in_map` prefers a non-declaration-only definition and otherwise returns the last registered type. There are also per-location maps for several type kinds. Synthesis routines rebuild qualified, pointer, reference, and function types in a target translation unit if constituent types can be found, then add them to global scope and canonicalize them.

Canonicalization groups types by internal pretty representation, then compares candidates against existing canonical types. It has special handling for declaration-only classes, ODR-relevant languages, ABIXML stored hashes, Linux kernel same-corpus/same-file optimization, debug self-comparison, and canonical type index assignment. After canonicalization, `maybe_adjust_canonical_type` backfills member function/static member symbols and exported function state on canonical classes, and reconciles artificial vs non-artificial function types.

Risks and sharp edges:
- `classes_have_same_layout` contains a suspicious base-specifier loop initialization: `s_bs_it = sc->get_base_specifiers().end()` means the loop body will not run, so base layout comparison may be skipped in this visible code.
- Several helpers assume non-null inputs after light checks, e.g. some `is_*` functions peel qualified types without verifying `is_type` returned non-null.
- `maybe_update_types_lookup_map` always pushes into vectors and does not deduplicate, so repeated registration can affect lookup ordering and memory.
- `get_cached_pretty_representation` warns that calling before full construction caches incomplete/wrong representations.
- Internal-name behavior must stay synchronized with external readers; comments specifically call out `die_qualified_name` in `abg-dwarf-reader.cc`.
- Location-based lookup is marked incomplete and currently returns only one type though comments say multiple types can share a location.
- Several debug paths use assertions or `abort`, which is acceptable for invariant violations but important when studying failure modes.

Study notes: this chunk is a good entry point for understanding libabigail’s type identity model. Read naming first, then lookup maps, then canonicalization. The key mental model is: textual/internal representation narrows candidates, structural equality confirms canonical identity, and canonical pointers become the fast equality path.
