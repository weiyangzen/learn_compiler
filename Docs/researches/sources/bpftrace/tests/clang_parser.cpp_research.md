# Research: sources/bpftrace/tests/clang_parser.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/clang_parser.cpp`
- Purpose: validates Clang-backed parsing of C definitions into bpftrace struct/type metadata and C-definition tables.
- Key symbols: `parse()` runs parse, attachpoint parse, args resolver, field analyser, and Clang parse; tests inspect `bpftrace.structs` and returned `ast::CDefinitions` for structs, unions, enums, typedefs, pointers, arrays, anonymous/nested records, bitfields, attributes, macros, BTF fallback/override, and builtin headers.
- Integration/risk/study notes: this is a major ABI-relevant suite because field offsets, sizes, array/string coercions, and bitfield masks must match Clang/BTF/DWARF expectations. Many assertions are layout-sensitive and some are endianness-conditional; BTF override behavior is intentionally strict and easy to regress.
