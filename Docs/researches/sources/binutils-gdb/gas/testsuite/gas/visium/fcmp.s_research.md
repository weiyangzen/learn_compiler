# Research: sources/binutils-gdb/gas/testsuite/gas/visium/fcmp.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/fcmp.s`
Purpose: negative syntax/semantic test for new GR6 `FCMP/FCMPE` destination restrictions. Important symbols/configuration: `{ dg-options "-mtune=gr6" }`; first `fcmp r1, f1, f2` expects error “can only use r0 as Dest register”, followed by accepted `fcmp r0,...` and short `fcmp f1,f2`. Dependencies/integration: enforces operand validation, not just opcode recognition. Risks/study: concise regression around an architectural constraint.
