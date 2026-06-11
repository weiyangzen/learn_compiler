# Research: sources/binutils-gdb/gas/testsuite/gas/i386/equ.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/equ.s`
Purpose: broad `.equ`/`.set` semantics test with constants, extern-like symbols, register aliases, segment aliases, chained aliases, x87 stack aliases, and expression-valued register addresses. It also uses `.if` assertions to check equality/inequality of equated symbols in both AT&T and Intel syntax. Integration role is high for symbol substitution rules; risk is context-sensitive reinterpretation of an equate as immediate, memory, register, or segment token.
