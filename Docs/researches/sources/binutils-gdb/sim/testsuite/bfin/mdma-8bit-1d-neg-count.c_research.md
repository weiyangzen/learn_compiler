# Research: sources/binutils-gdb/sim/testsuite/bfin/mdma-8bit-1d-neg-count.c

Source group: `group-000655-4ffd2f3a3941`
Grouped report: `Docs/researches/groups/group-000655-4ffd2f3a3941_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/mdma-8bit-1d-neg-count.c`
- Purpose/integration: reverse-direction 8-bit MDMA copy test.
- Key mechanics: same structure as the 32-bit negative-count test, but offsets start/end by one byte and use `mod=-1`.
- Dependencies/risks/study notes: catches byte-granularity address-update bugs that a word-mode implementation can hide.
