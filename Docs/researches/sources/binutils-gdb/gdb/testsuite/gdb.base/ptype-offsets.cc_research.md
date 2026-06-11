# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/ptype-offsets.cc

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/ptype-offsets.cc`
Purpose: comprehensive C++ layout fixture for `ptype /o`, covering vptr-induced offsets, holes, unions, nested structs, bitfields, in-struct typedefs, anonymous/embedded types, static members, and empty members. Key symbols: `struct abc` (virtual destructor, bitfields, union, typedef `my_int_type`), nested aggregate chain `tuv`/`xyz`/`pqr`/`qwe`/`poi`, bitfield-heavy `tyu`, nested/anonymous-rich `asd`, `static_member` with out-of-class definition `static_member::Empty`, and `empty_member`. Dependencies/integration: includes `<stdint.h>` for fixed-width fields; instantiated objects in `main()` force type emission. Risks/study notes: comments annotate expected holes/offset motivations; this is one of the densest ABI-layout study files in the set.
