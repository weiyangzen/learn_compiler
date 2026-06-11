# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-3.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-3.s`
Purpose: similar to previous but with explicit intermediate pops before true restores. Symbols/config: `foo`; extra pushes then pops `%rax`/`%r13`, then final restore pops. Dependencies/integration: SCFI must avoid misidentifying the intermediate pop as the official restore. Risks/study: subtle stack-state sequencing test.
