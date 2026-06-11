# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-ref-1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-ref-1.s`
Purpose: negative/edge tests for `.ref` directive parsing. Symbols/config: `.ref foo`, then malformed `.ref 1234`, `.ref a,`, `.ref ,`, `.ref`. Integration role: ensures diagnostics for invalid reference operands. Risks/study: tiny directive-grammar suite.
