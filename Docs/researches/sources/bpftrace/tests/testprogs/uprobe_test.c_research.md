# Research: sources/bpftrace/tests/testprogs/uprobe_test.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/uprobe_test.c`
Purpose: comprehensive C uprobe fixture covering globals, structs, arrays, `__int128`, branching, nested structs, and repeated calls in a loop. Important symbols: globals `GLOBAL_A..D`, structs `Foo/Bar`, functions `uprobeFunction1`, `uprobeFunction2`, `uprobeFunctionBranching`, `uprobeFunctionBar`, `uprobeFunctionUint128`; commented-out C23 anonymous-type test documents an unsupported/disabled case. Integration role: principal testbed for uprobe argument and return decoding across complex types. Risks/study notes: very broad coverage means changes here can affect many independent runtime tests.
