# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/imm-dest.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/imm-dest.s`
Purpose: negative testcase for illegal immediate destinations or immediate targets to unary ops. Symbols/config: comment states all should error; examples include `st d0,#2`, `mov.b d0,#4`, `inc.b #1`. Dependencies/integration: operand-role validation. Risks/study: clear diagnostic target file.
