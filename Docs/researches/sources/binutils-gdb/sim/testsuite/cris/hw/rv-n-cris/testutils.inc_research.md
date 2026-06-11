# Research: sources/binutils-gdb/sim/testsuite/cris/hw/rv-n-cris/testutils.inc

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/hw/rv-n-cris/testutils.inc`
CRIS assembly helper include extending `../../asm/testutils.inc`; key content is macro `singlevec` that emits a full exception vector table with one selected entry and configurable alignment. Integration role is ABI-relevant exception-table construction for simulator tests; study point is the V32 vs earlier alignment comment.
