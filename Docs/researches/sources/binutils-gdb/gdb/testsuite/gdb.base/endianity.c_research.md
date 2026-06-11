# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/endianity.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/endianity.c`
Purpose: tests DWARF `DW_AT_endianity` on a type with scalar fields, bitfield, float, complex, and optional opposite scalar-storage-order. Key symbols/config: `struct otherendian`, optional `scalar_storage_order` attribute gated by `TEST_SSO`, `do_nothing(&o)` start marker. Dependencies/integration: compiler support for `scalar_storage_order` and endian-aware DWARF emission. Risks/study notes: build behavior varies by target endianness and compiler support.
