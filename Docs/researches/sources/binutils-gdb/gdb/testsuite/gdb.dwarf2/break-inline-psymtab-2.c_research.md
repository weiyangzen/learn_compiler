# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/break-inline-psymtab-2.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/break-inline-psymtab-2.c`
Purpose: provides the real inline body for partial-symbol-table breakpoint tests. `bar()` is `static inline always_inline`, writes global `a = 2`, and is invoked via `foo()`.
Important symbols/configuration: global `a`, inline `bar`, out-of-line `foo`. Dependencies/integration: paired with another TU so GDB can test breakpoints on inlined code discovered from psymtabs. Risks/study notes: `always_inline` makes test behavior optimization-sensitive by design.
