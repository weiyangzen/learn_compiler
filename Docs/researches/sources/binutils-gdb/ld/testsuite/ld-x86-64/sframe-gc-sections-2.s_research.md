# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-gc-sections-2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-gc-sections-2.s`
Purpose: three text sections with CFI, where `start` jumps to `foo` and `bar` is intended to be GC’d; comment states there should be no SFrame info for removed `bar`. Integration role is validating SFrame generation under `--gc-sections`. Study note: discarded-code unwind pruning is the key behavior.
