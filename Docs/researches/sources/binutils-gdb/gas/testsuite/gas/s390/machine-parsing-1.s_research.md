# Research: sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s390/machine-parsing-1.s`
Purpose: parser coverage for valid-ish `.machine` directive spellings, including quoted strings and repeated `+feature`/`+nofeature` modifiers. Symbols/config: `foo`; also includes unknown `foo` forms to test diagnostic handling or deferred validation. Dependencies/integration: `.machine` lexer/parser. Risks/study: syntax-focused rather than opcode-focused.
