# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/pie2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/pie2.s`
Purpose: embeds `.long foo` in `.text` before defining data symbol `foo`. Integration role is PIE-invalid absolute relocation test. Risk/study note: absolute text relocation inside executable code/data stream is the key issue.
