# Research: sources/binutils-gdb/gold/testsuite/aarch64_pr23870_bar.c

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_pr23870_bar.c`
Minimal provider of `int bar(void)` returning `0x55`. It is one side of a three-file regression test; risk is essentially nil except that the exact constant is part of the linker/relocation contract exercised by callers.
