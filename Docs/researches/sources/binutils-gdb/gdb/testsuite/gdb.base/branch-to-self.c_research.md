# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/branch-to-self.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/branch-to-self.c`
Purpose: inferior that may compile to a self-branching infinite loop, with an alarm handler that mutates `counter`. Integration role is testing whether GDB can manage stop/step behavior when the PC may not advance in the conventional way.
