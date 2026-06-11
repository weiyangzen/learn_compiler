# Research: sources/binutils-gdb/gdb/python/py-type.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-type.c`
- Purpose: exposes `gdb.Type`, `gdb.Field`, and type iterators, including field inspection, type construction/transformation, template argument lookup, and type metadata queries.
- Important symbols: `type_object`, `field_object`, `typy_iterator_object`; `convert_field` synthesizes Python `gdb.Field` objects by populating dynamic attributes on a dict-backed wrapper; methods support `array`, `vector`, `pointer`, `reference`, `target`, `const`, `volatile`, `unqualified`, `strip_typedefs`, `range`, `template_argument`, field iteration/mapping, and `optimized_out`.
- Dependencies: type/value systems, demangling/template parsing, language/type printers, objfile registries, Ada helpers, Python dict-wrapper utilities.
- Integration role: this is the core Python reflection layer for GDB types and is also used by other wrappers that need to materialize a `gdb.Type`.
- Risks: type lifetime is complex, handled by `typy_registry` plus `typy_invalidator`, which copies objfile-owned types to arch-owned types when objfiles go away; many operations call `check_typedef`, `lookup_*_type`, or demangler paths that can throw; field objects are mostly dynamic attribute bags, so attribute presence depends on how `convert_field` populated them.
- Study notes: `gdb.Type` acts both like an object and a mapping keyed by field name; array `fields()` is a special case that returns a single range field; legacy template argument resolution parses demangled type names when DWARF template metadata is absent.
