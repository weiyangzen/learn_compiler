# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/calling-convention.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/calling-convention.c`
Purpose: dummy function returning `42` for tests that replace or inspect calling-convention metadata in DWARF. `foo` and `main` both export labels.
Important symbols/configuration: `foo_label`, `main_label`. Dependencies/integration: lets GDB compare actual callable code with debug-declared calling convention attributes. Risks/study notes: runtime behavior is irrelevant beyond producing a call edge and stable symbol addresses.
