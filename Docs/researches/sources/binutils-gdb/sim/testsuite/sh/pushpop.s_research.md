# Research: sources/binutils-gdb/sim/testsuite/sh/pushpop.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/pushpop.s`
Purpose: tests multi-register push/pop style instructions `movml.l` and `movmu.l`, including stack layout and PR inclusion. Important symbols are `_stack` from the harness, many `assertmem` checks on descending stack addresses, and restoration checks after `@r15+`. Risk: it assumes a precise memory frame layout, so ABI/harness mismatches will break it loudly.
