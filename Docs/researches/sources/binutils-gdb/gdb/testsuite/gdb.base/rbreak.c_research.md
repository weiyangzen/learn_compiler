# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/rbreak.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/rbreak.c`
Purpose: main TU for `rbreak` tests, pairing with another object that has overlapping symbol names. Key symbols: static `foo()` returning `1`, external `bar()`, and `main()` returning `foo() + bar()`. Dependencies/integration: linked with `rbreak-2.c`; combined symbol set lets GDB test regex matching across local and external functions. Risks/study notes: the duplication of `foo` across TUs is the central symbol-resolution feature.
