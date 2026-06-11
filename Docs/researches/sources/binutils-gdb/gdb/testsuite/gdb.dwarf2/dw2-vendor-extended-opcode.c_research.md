# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-vendor-extended-opcode.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-vendor-extended-opcode.c`
- Purpose: simple call sequence used as a code substrate for vendor-extended DWARF opcode tests.
- Important symbols/configuration: empty `foo()`, `main()` with labels `main_label` and `main_label_2`, calling `foo()`.
- Dependencies/integration: the visible source has no vendor extension; those opcodes must be added externally in debug metadata.
- Risks/study notes: deliberately minimal so failures can be attributed to debug-expression handling, not control flow.
