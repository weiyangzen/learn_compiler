# Research: sources/binutils-gdb/gdb/m2-typeprint.c

Source group: `group-000326-bf1b8710a73c`
Grouped report: `Docs/researches/groups/group-000326-bf1b8710a73c_research.md`

## `sources/binutils-gdb/gdb/m2-typeprint.c`

- Purpose: Modula-2 type pretty-printer, including special cases for sets and unbounded arrays encoded as structs.
- Important symbols:
  - `m2_print_type` dispatcher over GDB `type_code`.
  - Specialized printers: `m2_array`, `m2_pointer`, `m2_ref`, `m2_procedure`, `m2_range`, `m2_enum`, `m2_record_fields`.
  - Structural recognizers: `m2_is_long_set`, `m2_is_long_set_of_type`, `m2_is_unbounded_array`, `m2_unbounded_array`.
  - `m2_language::print_typedef` for Modula-2 syntax.
- Dependencies: GDB type/value/printing infrastructure, CLI styling, `m2-lang.h`, and generic helpers like `print_type_scalar`.
- Integration role: converts internal GDB type models into Modula-2 source-like syntax, including compiler-specific encodings:
  - long sets as consecutive anonymous `SET` fields in a struct
  - unbounded arrays as two-field structs with `_m2_contents` and `_m2_high`
- Risks:
  - Long-set and unbounded-array detection is pattern-based and naming-sensitive.
  - Some printers intentionally simplify or omit low-level layout details, especially packed fields and unions.
  - `m2_get_discrete_bounds` works around signed `CHAR` behavior locally instead of centrally.
- Study notes: the file is partly formatter, partly schema recognizer. The recognizers are reused by value printing and expression evaluation.
