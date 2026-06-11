# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/mark-plt-2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/mark-plt-2.s`
Purpose: mixes TLSDESC call sequence with a later direct `call bar`. Integration role is testing that PLT-marking logic does not confuse TLS descriptor calls with normal function calls. Risk/study note: the `.nops 10` padding suggests displacement-sensitive matching.
