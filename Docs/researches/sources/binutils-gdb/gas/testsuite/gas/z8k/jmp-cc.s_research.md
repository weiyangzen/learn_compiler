# Research: sources/binutils-gdb/gas/testsuite/gas/z8k/jmp-cc.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z8k/jmp-cc.s`
Purpose: condition-code alias/case/whitespace parsing test for `jr/jp`. Important symbols: target `dd`; covers many synonyms (`f`, `lt`, `ule`, `ov/pe`, `c/ult`, `nc/uge`, bare `jr dd`). Dependencies/integration: validates condition-name table, alias parsing, and permissive whitespace handling. Risks/study: frontend grammar-focused rather than range-focused.
