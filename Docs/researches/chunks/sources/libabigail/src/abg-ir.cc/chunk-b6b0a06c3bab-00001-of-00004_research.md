## `sources/libabigail/src/abg-ir.cc` partial chunk

This chunk implements core libabigail IR infrastructure: interned strings, source locations, translation units, type maps, ELF symbols, environments, declaration/scope bases, type peeling/cloning helpers, member metadata, comparison support, and traversal hooks. It is foundational for ABI corpus construction, type canonicalization, ABI comparison, and binary symbol modeling.

Important visible symbols include `interned_string_pool`, `location_manager`, `type_maps`, `translation_unit`, `elf_symbol`, `elf_symbol::version`, `dm_context_rel`, `environment`, `type_or_decl_base`, `decl_base`, `scope_decl`, `global_scope`, and many helper functions such as `strip_typedef`, `peel_qualified_or_typedef_type`, `add_decl_to_scope`, `compute_aliases_for_elf_symbol`, and `compare_using_locations`.

Dependencies are mostly libabigail internal/public headers: `abg-interned-str.h`, `abg-ir.h`, `abg-corpus.h`, `abg-regex.h`, plus private headers `abg-corpus-priv.h`, `abg-comp-filter.h`, and `abg-ir-priv.h`. Standard dependencies include containers, smart pointers, streams, RTTI, hashing, and `<cxxabi.h>`. The file relies heavily on PIMPL structs, `shared_ptr`/`weak_ptr`, `dynamic_cast`, visitor traversal, interned names, and debug-only compile flags such as `WITH_DEBUG_SELF_COMPARISON` and `WITH_DEBUG_TYPE_CANONICALIZATION`.

Key implementation roles:
- `environment` owns shared canonicalization state, interned strings, config, canonical type maps, and singleton-like IR nodes for `void`, `void*`, and variadic parameter marker types.
- `translation_unit` ties a global scope, path metadata, language, address size, type maps, location manager, and corpus membership together.
- `scope_decl` owns member declarations/types/scopes, updates qualified names on insertion, sets translation units, tracks canonical types, and provides sorted caches.
- `decl_base` stores names, linkage names, locations, visibility, scope relationship, declaration/definition links, anonymous/naming typedef state, and cached pretty names.
- `elf_symbol` models ABI-relevant ELF symbol identity: name, type, binding, visibility, version, definition/common status, aliases, Linux kernel `ksymtab` metadata, CRC, namespace, and suppression state.
- Type comparison and canonicalization helpers use canonical pointers when available, hash prechecks, recursive comparison cycle detection, and environment-level comparison caches.
- Member helpers encode ABI layout facts: data-member offset, laid-out state, anonymous data-member nesting, member function const/ctor/dtor/virtual/vtable offset state.

Risks and notable visible issues:
- `expanded_location::operator==` compares columns with `column_ && l.column_` instead of equality; this treats any two nonzero columns as equal.
- `string_to_translation_unit_language("LANG_Fortran18")` returns `LANG_Fortran23`, likely a typo.
- `is_cplus_plus_language` includes C++03/11/14/20/23 and generic C++, but visibly omits `LANG_C_plus_plus_17`.
- `operator<<(std::ostream&, decl_base::visibility)` builds `r` but never writes it to `o`.
- Several helpers assume non-null/specific relationships and enforce with `ABG_ASSERT`; misuse can abort rather than fail gracefully.
- Many sorted caches are invalidated manually; mutations outside expected paths could leave stale ordering.
- Alias/common symbol chains are circular and require correct main-symbol invariants.

Study notes:
- Read this as the IR ownership and identity layer: scopes own declarations, translation units own scopes/types, and environments own cross-corpus canonicalization state.
- ABI comparison depends on both structural equality and canonical type identity; debug flags alter comparison diagnostics but not the public model.
- ELF symbol equality is intentionally ABI-aware: versions, publicness, definition/common state, CRC/namespace, and variable size matter; aliases can make differently named functions compare equal.
- Anonymous types and anonymous data members receive special handling because their ABI identity cannot rely only on source names.
- The chunk ends mid-helper near anonymous internal type naming, so name-building behavior is only partially visible here.
