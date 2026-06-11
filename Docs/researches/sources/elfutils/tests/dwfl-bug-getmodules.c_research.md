# Research: sources/elfutils/tests/dwfl-bug-getmodules.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/dwfl-bug-getmodules.c`
Purpose: regression test for iterating modules while querying address->module inside the callback. Important symbols: `iterate`, `dwfl_getmodules`, saved continuation offset, `dwfl_addrmodule(arg, 0x2100)`. Dependencies/integration: synthetic modules only. Study note: probes iterator stability/reentrancy assumptions inside libdwfl.
