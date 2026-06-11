# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/next-bp-other-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/next-bp-other-thread.c`
Purpose: `next` while another thread can hit a breakpoint. Important symbols: `global_zero` for conditional breakpoint use, barrier, child loop breakpoint, main `sleep(2)` wait-thread breakpoint. Integration role: main is step-controlled while worker loops independently. Risk: child never exits on its own.
