# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-diag-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-diag-2.s`
Purpose: diagnostic testcase for asymmetrical restore ordering. Symbols/config: `foo`; saves `%r12/%rbx`, but pops `%r12` then `%rbx` after local deallocation. Dependencies/integration: SCFI should warn that restore order does not match save-stack expectations. Risks/study: comment states the intent directly.
