# Research: sources/binutils-gdb/gas/testsuite/gas/z8k/reglabel.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z8k/reglabel.s`
Purpose: lexer/parser test that labels starting with register-like prefixes are still treated as symbols. Important symbols: many labels such as `sp_label`, `r0_label`, `rr0_label`, `rh0_label`, `rl0_label`, `r00_label`, each referenced by `lda r0,label`. Dependencies/integration: protects against tokenization ambiguities between register names and identifiers. Risks/study: high frontend value; comments note which names are not real registers.
