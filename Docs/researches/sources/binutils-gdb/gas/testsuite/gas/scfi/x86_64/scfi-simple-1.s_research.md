# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-simple-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-simple-1.s`
Purpose: very simple SCFI smoke test. Symbols/config: `foo`; `pushq %rbp` then immediate `ret` without full teardown. Dependencies/integration: SCFI tolerance of odd but syntactically valid function bodies. Risks/study: comment notes it is weird but currently accepted.
