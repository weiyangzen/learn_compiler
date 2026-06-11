# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/pieces.c`
Human-readable source for `pieces.S`, intentionally not compiled in the test. It defines structs `A`, `B`, `C`, noinline helpers `bar`, `f1`-`f6`, and `main`, each shaped to encourage scalar replacement or split storage of aggregate members. Study note: the comments embed expected GDB probes, so this file documents the semantic intent while `.S` preserves the exact debug encoding.
