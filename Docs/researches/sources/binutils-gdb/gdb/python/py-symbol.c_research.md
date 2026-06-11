# Research: sources/binutils-gdb/gdb/python/py-symbol.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-symbol.c`
- Purpose: exposes `gdb.Symbol` objects and symbol lookup helpers.
- Important symbols: `symbol_object` wraps `symbol*`; registry `sympy_registry` memoizes/invalidate wrappers by objfile or arch ownership; property getters expose type, symtab, names, location class, domain, line, and classification booleans; `sympy_value` reads symbol value optionally in a frame; module functions implement `lookup_symbol`, `lookup_global_symbol`, `lookup_static_symbol`, `lookup_static_symbols`.
- Dependencies: frame/block/symbol lookup APIs, value reading, objfile/symtab/type wrappers, domain conversion helpers, Python registry infrastructure.
- Integration role: primary Python symbol introspection and lookup surface, bridging source-level names to live values and metadata.
- Risks: symbol validity depends on registry invalidation; `sympy_value` notes a visible limitation for nested-function/block-sensitive lookups because it cannot recover the original lookup block; static-symbol lookup behavior changes depending on availability of a selected frame/current block.
- Study notes: symbols not owned by an objfile are tracked against `arch()` instead; `lookup_symbol` returns a 2-tuple `(symbol_or_none, is_field_of_this)`; `is_constant`/`is_function`/`is_variable` are inferred from `loc_class()`.
