# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/reg-prefix.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/reg-prefix.s`
Purpose: regression for `--mreg-prefix=%`, ensuring prefixed registers remain distinguishable from symbols. Symbols/config: comment states intent; label named `d0`; uses `%d1`, `%d0`, and symbol `d0`. Dependencies/integration: lexer configuration and symbol/register disambiguation. Risks/study: important CLI-mode regression.
