# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw4-sig-type-unused.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw4-sig-type-unused.S`
- Purpose: DWARF4 `.debug_types` testcase with unused type units, including a duplicate signature.
- Important symbols/configuration: empty CU in `.debug_info`; macro `unit` emits type units with signatures `(0x01234567,0x01234567)` twice for `foo`, and `(0x89abcdef,0x89abcdef)` once for `bar`; type DIEs are simple empty `DW_TAG_structure_type`s.
- Dependencies/integration: stresses GDB’s type-unit loading/deduplication even when no CU references the signatures.
- Risks/study notes: duplicate unused signatures should not cause crashes or incorrect cross-unit resolution.
