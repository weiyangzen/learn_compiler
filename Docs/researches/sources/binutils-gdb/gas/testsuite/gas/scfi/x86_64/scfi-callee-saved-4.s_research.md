# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-4.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-4.s`
Purpose: realistic SCFI testcase from compiled code with callee-saved regs used as scratch and stored locals. Symbols/config: `byte_insert_op1`; saves `%rbp/%r12/%rbx`, uses stack locals, loads `%rbx` from memory in a way that must not count as restore, then normal epilogue. Dependencies/integration: restore detection must use saved-slot provenance, not raw register writes. Risks/study: important false-positive control file.
