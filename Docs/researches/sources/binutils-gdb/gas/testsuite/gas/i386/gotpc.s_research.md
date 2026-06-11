# Research: sources/binutils-gdb/gas/testsuite/gas/i386/gotpc.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/gotpc.s`
- Purpose: tests `_GLOBAL_OFFSET_TABLE_` and `@GOTOFF` expressions in arithmetic, loads/stores, data emission, and Intel syntax.
- Important symbols/config: label `test`; repeated `_GLOBAL_OFFSET_TABLE_+[.-test]` expressions, `%gs:` variants, `.long` data references, and a final Intel `OFFSET FLAT:_GLOBAL_OFFSET_TABLE_`.
- Dependencies/integration: stresses PIC/GOT expression parsing, section-relative arithmetic, relocation selection, and segment-override coexistence.
- Risks/study notes: expression-heavy rather than instruction-heavy; good file for studying how GAS accepts linker-oriented symbolic arithmetic in multiple contexts.
