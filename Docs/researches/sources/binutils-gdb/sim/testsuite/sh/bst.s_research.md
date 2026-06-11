# Research: sources/binutils-gdb/sim/testsuite/sh/bst.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/bst.s`
Purpose: tests `bst.b`/`bst`, which store the T flag into a bit position. Important setup is `sett` to force T=true and then repeated writes into zeroed memory/register state. Study note: compare with `bset.s`; this file proves the instruction sources the flag, not a hardcoded `1`.
