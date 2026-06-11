# Research: sources/binutils-gdb/sim/testsuite/sh/frchg.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/frchg.s`
Purpose: checks `frchg` toggling the FPSCR register-bank bit `0x200000`. It is structurally identical to `fpchg.s` but targets a different control bit. Study note: useful when separating bank switching bugs from precision/size mode bugs.
