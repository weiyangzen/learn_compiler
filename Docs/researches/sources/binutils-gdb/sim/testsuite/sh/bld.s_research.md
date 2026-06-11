# Research: sources/binutils-gdb/sim/testsuite/sh/bld.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/bld.s`
Purpose: tests `bld.b` and `bld`, which load a selected bit into the T flag without modifying the source. Important integration is via `bf8k`/`bt8k` branches and preserved-register checks. Study note: this file is primarily about condition-code semantics, not data movement.
