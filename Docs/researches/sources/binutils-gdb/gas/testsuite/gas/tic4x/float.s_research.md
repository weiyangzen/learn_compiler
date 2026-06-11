# Research: sources/binutils-gdb/gas/testsuite/gas/tic4x/float.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/float.s`
Purpose: tests TIC4x floating literal syntax in instructions and data directives. Important symbols/config: `ldf` with GAS `0e...` and TI `0.5` styles, plus `.float/.single/.double/.ldouble/.ieee`. Dependencies/integration: numeric lexer/parser and floating constant encoding across several directives. Risks/study notes: includes odd forms like `0e-1.0e25`; good lexer stress.
