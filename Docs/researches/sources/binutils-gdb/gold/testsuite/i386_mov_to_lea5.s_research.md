# Research: sources/binutils-gdb/gold/testsuite/i386_mov_to_lea5.s

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/i386_mov_to_lea5.s`
Purpose: protected-symbol variant. `foo` is `.protected`, and `bar` references `foo@GOT`; integration is to verify gold’s relaxation decision for protected, non-fully-preemptible symbols. Study note: protected handling often diverges from hidden/default and is easy to regress.
