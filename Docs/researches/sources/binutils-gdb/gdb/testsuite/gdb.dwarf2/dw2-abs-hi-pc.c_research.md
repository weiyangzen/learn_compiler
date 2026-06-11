# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc.c`
Purpose: driver for the `hello`/`world` absolute-high-PC pair. It defines shared global `v` and calls both external functions.
Important symbols/configuration: `extern void hello(void), world(void); int v;`. Dependencies/integration: links the two code+DWARF halves into one executable GDB can inspect. Risks/study notes: no labels here; its main role is to keep both functions live.
