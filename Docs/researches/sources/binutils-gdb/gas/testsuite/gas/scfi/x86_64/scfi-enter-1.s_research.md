# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-enter-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-enter-1.s`
Purpose: SCFI coverage for `enter`/`leave`. Symbols/config: `foo`; `enter $0,$0`, save/restore `%rbx`, then `leave` and `ret`. Dependencies/integration: SCFI must model x86 macro-instructions affecting frame state. Risks/study: uncommon but important ABI pattern.
