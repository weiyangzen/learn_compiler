# Research: sources/binutils-gdb/gas/testsuite/gas/cris/binop.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/binop.s`
Purpose: template-driven exhaustive CRIS binary-op coverage via `@OC@` substitution across `.b/.w/.d`, register/memory/immediate forms, indexed modes, autoincrement, ternary forms, and destination-memory variants. Key symbols are range/offset constants (`const_int_32`, `three2767`, `externalsym`, `notstart`); it depends on the CRIS parser, expression folding, and relocation handling. Risk/study: comments explicitly note missing 16/32-bit offset cases, so coverage is broad but intentionally not complete.
