# Research: sources/binutils-gdb/gas/testsuite/gas/pe/seh-x64-err-1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/seh-x64-err-1.s`
Purpose: negative test suite for invalid SEH directive placement/usage. Symbols/config: `.seh_*` outside `.seh_proc`, foreign directives `.seh_eh/.seh_32/.seh_no32`, wrong-segment transitions into `.data`. Integration role: ensures gas reports structural SEH errors. Risks/study: useful checklist of forbidden contexts for `.seh_*` pseudo-ops.
