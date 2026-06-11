# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/opr-indirect-expr.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/opr-indirect-expr.s`
Purpose: regression for indirect expression operands. Symbols/config: `ld d7,[FOO+1]`; `FOO` must come externally from harness or paired setup. Dependencies/integration: expression evaluation inside indirect brackets. Risks/study: tiny and context-dependent.
