# Research: sources/binutils-gdb/gold/defstd.cc

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/defstd.cc`
- Purpose: defines the static tables describing standard linker-defined symbols such as array bounds, segment markers, and `_end`/`etext`-style symbols.
- Important symbols/configuration:
  - `in_section[]`: symbols anchored to output sections like `.preinit_array`, `.init_array`, `.fini_array`, `.stack`.
  - `in_segment[]`: symbols anchored to load segments and segment-relative positions such as `__executable_start`, `__ehdr_start`, `etext`, `_edata`, `__bss_start`, `_end`.
  - `define_standard_symbols(...)`: feeds both tables into `symtab->define_symbols(...)`, using `layout->script_options()->saw_sections_clause()` to adjust behavior.
- Dependencies: `symtab.h`, `layout.h`, `defstd.h`, `elfcpp` enums, and `Define_symbol_in_section` / `Define_symbol_in_segment` types from included headers.
- Integration role: supplies canonical linker-defined ELF symbols during layout/symbol-table finalization.
- Risks:
  - Many entries use `only_if_ref`; symbol presence depends on whether the link references them.
  - Visibility differs intentionally (`STV_HIDDEN` for some starts, default for legacy names); consumers must not assume uniform export semantics.
  - Actual placement semantics depend on `Layout` and script handling not shown here.
- Study notes: this file is data-heavy; the important distinction is section-relative versus segment-relative standard symbol definitions.
