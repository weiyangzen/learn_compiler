# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unusual-field-names.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unusual-field-names.c`
- Purpose: minimal struct/field testcase.
- Important symbols/configuration: `struct foo { int field; }`, global `obj`, global pointer `ptr = &obj`, `main` returns `obj.field`.
- Dependencies/integration: likely intended for externally altered DWARF field naming, since the visible C field name is ordinary.
- Risks/study notes: source alone does not contain unusual names; any oddity must be introduced at debug-info level elsewhere.
