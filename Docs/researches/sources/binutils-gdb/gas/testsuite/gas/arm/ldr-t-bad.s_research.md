# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ldr-t-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr-t-bad.s`
Purpose: negative Thumb load/store constraint test. Important symbols/config: writeback hazards, IT-block restrictions with `r15`, bad register-index use, and `ldrt r0,=0x0` regression line. Dependencies: Thumb load/store semantic validator and pseudo-op restrictions. Integration role: Thumb counterpart to `ldr-bad.s`. Risks/study: comments are the main study guide.
