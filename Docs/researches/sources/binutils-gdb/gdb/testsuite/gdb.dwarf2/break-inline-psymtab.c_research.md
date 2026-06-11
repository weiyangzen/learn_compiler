# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/break-inline-psymtab.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/break-inline-psymtab.c`
Purpose: companion TU that just calls external `foo()`. It separates caller and inline-containing callee across compilation units.
Important symbols/configuration: `extern int foo(void); main -> foo`. Dependencies/integration: used with `break-inline-psymtab-2.c` to test psymtab expansion and inline breakpoint resolution across TUs. Risks/study notes: source is intentionally skeletal because the interesting inline metadata lives elsewhere.
