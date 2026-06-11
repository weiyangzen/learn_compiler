# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-be.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-be.s`
Purpose: verifies endianness option/directive mismatch detection. Important symbols/config: target-limited DejaGnu directives, `-little` command-line option, `.big` directive, expected `-big required` error. Dependencies/integration: assembler option state must be cross-checked against section endianness directives. Risks/study notes: catches configuration drift rather than instruction parsing bugs.
