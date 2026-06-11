# Research: sources/binutils-gdb/gas/testsuite/gas/epiphany/sample.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/sample.s`
Purpose: compact positive sample that covers most Epiphany instruction families through macros instead of exhaustive operand matrices. Symbols/config: macros `test`, `test3i`, `test3`, `testmem`, `testmov`; base symbols `foodata` and `footext`. Dependencies/integration: useful as a readable parser/encoder smoke test and as documentation of accepted syntax forms. Risks/study: macro expansion hides exact emitted instruction count; coverage is broad but not boundary-oriented like `allinsn.s`.
