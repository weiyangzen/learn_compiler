# Research: sources/binutils-gdb/gprofng/src/Symbol.cc

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/Symbol.cc`
- Purpose: implements symbol utilities and debug dumping for `Symbol`/`Range`, including creation of profiler `Function` objects from symbols.
- Important symbols/config: `Symbol::get_symbol()` supports lookup by exact PC value or linker name; `sort_by_name()` returns a copied sorted vector; `find_symbols()` matches sorted symbols against sorted address ranges; `createFunction()` materializes a `Function` in a `Module`.
- Dependencies/integration: depends on `DbeSession`, `Function`, `LoadObject`, `Module`, and `Vector` specializations; complements `Stabs` by offering symbol-centric helpers once symbol vectors already exist.
- Risks/study notes: PC lookup is exact-value only here, unlike `Stabs::map_PC_to_sym()` which supports ranges; ownership remains manual (`name` freed in destructor); `find_symbols()` assumes both inputs are pre-sorted.
