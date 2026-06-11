# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-weird-type-len.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-weird-type-len.c`
- Purpose: exercises debug/type handling around a nested struct containing a 24-bit bit-field.
- Important symbols/configuration: `struct foo_t { int field : 24; }`; `struct bar_t { struct foo_t f; }`; `get_bar()` labels `get_bar_label`, initializes `b.f.field = 0`, returns by value; `main` labels `main_label`, stores result, returns bit-field.
- Dependencies/integration: depends on compiler-emitted ABI/debug rules for small bit-field-containing aggregates returned by value.
- Risks/study notes: good study point for how bit-field widths affect DWARF type lengths and returned-object representation.
