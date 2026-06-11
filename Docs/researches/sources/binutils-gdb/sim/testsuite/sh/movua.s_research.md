# Research: sources/binutils-gdb/sim/testsuite/sh/movua.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/movua.s`
Purpose: exercises unaligned 32-bit loads `movua.l` in normal and post-increment forms across many byte offsets. Important configuration is compile-time endianness branching with `#ifdef LITTLE`, and pointer assertions after `@r1+`. Risk/study: this is one of the best visible specs here for unaligned load byte assembly; failures may be endianness-specific.
